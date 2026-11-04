**Summary**: StartER offers a complete and secure password-less authentication implementation (**Magic Link**), based on opaque tokens stored in the database and a session **JWT** stored in a **secure cookie**.

**What you'll learn:**
- Understand the magic link authentication flow
- Identify how JWTs are stored and verified via secure cookies
- Use `req.me` to access the current user in your own modules

## How authentication works

The process in StartER relies on a login link sent by email:

1. The user enters their email address.
2. The server generates an **opaque token** (random bytes), hashes it, stores it in the database, and sends the link via SMTP (or displays it in the terminal during development).
3. The user clicks the link and reaches a verification page.
4. The server checks the token's validity (not expired, not consumed).
5. A session **JWT token** is generated and stored in an **HTTP-only cookie**.
6. The React frontend is notified of the login via the `useMe()` hook.

```text
  Browser                    Express Server              Database
     │                            │                          │
     │  POST /auth/magic-link     │                          │
     │  { email }                 │                          │
     │───────────────────────────>│                          │
     │                            │  Find or create user     │
     │                            │─────────────────────────>│
     │                            │<─────────────────────────│
     │                            │                          │
     │                            │  Store hashed token      │
     │                            │─────────────────────────>│
     │                            │                          │
     │                            │  Send email ────────────────>>
     │                            │                          │
     │  204 No Content            │                          │
     │<───────────────────────────│                          │
     │                            │                          │
     │  User clicks link          │                          │
     │                            │                          │
     │  POST /auth/verify         │                          │
     │  { token }                 │                          │
     │───────────────────────────>│                          │
     │                            │  Compare hash            │
     │                            │─────────────────────────>│
     │                            │  ✓ Valid, not expired    │
     │                            │<─────────────────────────│
     │                            │                          │
     │  Set-Cookie:               │                          │
     │  __Host-auth=<JWT>         │                          │
     │<───────────────────────────│                          │
     │                            │                          │
     │  GET /users/me             │                          │
     │  Cookie: __Host-auth       │                          │
     │───────────────────────────>│                          │
     │                            │  Verify JWT, load user   │
     │                            │─────────────────────────>│
     │  { id, email, name }       │                          │
     │<───────────────────────────│                          │
```

## Implementation in StartER

### Server-side: Express

Authentication features are grouped in the `auth` module:

```
src/express/modules/auth/
├── authActions.ts    (Business logic and middleware)
├── authRepository.ts (Database token access)
└── authRoutes.ts     (Endpoint definitions)
```

#### Main endpoints

| Method | Route                   | Action                   | Description                                  |
| ------- | ----------------------- | ------------------------ | -------------------------------------------- |
| POST    | `/api/auth/magic-link`  | `sendMagicLink`          | Sends the login link by email                |
| POST    | `/api/auth/verify`      | `verifyMagicLink`        | Verifies the opaque token and sets the cookie |
| POST    | `/api/auth/logout`      | `destroyAccessToken`     | Logout (deletes the cookie)                  |
| GET     | `/api/users/me`         | `readMe`                 | Returns the connected user (`req.me`)        |

#### Sending the link (`sendMagicLink`) and hybrid email strategy

When a user requests a link, the server finds or creates the user, generates a secure random token, and then stores its SHA-256 hash in the database.

To facilitate local development without requiring the immediate configuration of a tool like Docker or Mailpit, StartER adopts a **hybrid email** approach:

* **In development**: if the `SMTP_URL` variable is not defined in your `.env`, the magic login link will not be sent by email, but will be **displayed in the console** of your terminal. You can click on it to log in.
* **In production**: `SMTP_URL` becomes mandatory. The server will refuse to start without it to ensure the application is actually capable of sending emails to real users.

```typescript
const magicLink = `${trustedBaseUrl}/verify?token=${rawToken}`;

if (transporter) {
  // The transporter has been configured with the SMTP_URL variable from the .env
  await transporter.sendMail({
    from: "starter@mail.com",
    to: email,
    subject: "Login link",
    html: `<a href="${magicLink}">Click here to login</a>`,
  });
} else {
  // Development fallback: display the link in the console
  console.info(`Magic Link for ${email}:`);
  console.info(magicLink);
}
```

##### Configuring SMTP mailers for production

StartER uses [Nodemailer](https://nodemailer.com/) under the hood. In production, configure `SMTP_URL` in your `.env` file using standard connection string format (`smtp://[user:password@]host:port` or `smtps://...`).

Here are copy-pasteable configuration examples for popular mail providers:

```bash
# 1. Local Docker / Mailpit
SMTP_URL=smtp://localhost:1025

# 2. Resend (https://resend.com)
SMTP_URL=smtp://resend:re_123456789@smtp.resend.com:587

# 3. SendGrid
SMTP_URL=smtp://apikey:SG.your_api_key_here@smtp.sendgrid.net:587

# 4. Mailgun
SMTP_URL=smtp://postmaster%40yourdomain.com:your_password@smtp.mailgun.org:587

# 5. Custom Secure SMTP (TLS / Port 465)
SMTP_URL=smtps://user%40example.com:app_password@smtp.gmail.com:465
```

> [!IMPORTANT]
> **Fail-fast enforcement**: When `NODE_ENV=production`, `src/env/server.ts` enforces `SMTP_URL` via Zod schema refinement. If `SMTP_URL` is omitted or invalid in production, the server will intentionally fail to start immediately upon boot, preventing silent failures when users request magic login links.

##### DKIM Email Signing for Deliverability

To prevent magic login links from landing in spam/junk folders, StartER supports cryptographic [DKIM (DomainKeys Identified Mail)](https://nodemailer.com/dkim/) signing via Nodemailer.

Configure DKIM in your `.env` file:

```bash
# Path to your PEM private key file OR inline PEM string starting with -----BEGIN
DKIM_PRIVATE_KEY=/etc/ssl/dkim/private.key

# Optional overrides:
# DKIM_DOMAIN=example.com     # Defaults to SMTP_URL hostname (with leading mail./smtp. stripped)
# DKIM_SELECTOR=mail          # Defaults to "mail"
```

> [!TIP]
> **Generating a DKIM key pair**:
> You can generate a 2048-bit RSA key pair using OpenSSL:
> ```bash
> openssl genrsa -out dkim-private.pem 2048
> openssl rsa -in dkim-private.pem -pubout -out dkim-public.pem
> ```
> Then publish the public key in your domain's DNS as a `TXT` record at `<selector>._domainkey.<domain>` (e.g. `mail._domainkey.example.com`).

#### Verification and session (`verifyMagicLink`)

When the user clicks the link:
1. The client sends the token to the server.
2. The server compares the received hash with the one in the database.
3. If valid, it generates a session JWT and places it in a secure cookie:

```typescript
const sessionTimeoutMs = 7 * 24 * 60 * 60 * 1000; // 7 days

const cookieOptions: CookieOptions = {
  httpOnly: true,
  secure: true,
  sameSite: "strict",
  maxAge: sessionTimeoutMs,
};

res.cookie("__Host-auth", sessionToken, cookieOptions);
```

#### `verifyAccessToken` middleware and `req.me`

Some routes require identifying the user. StartER injects the **complete User entity** into `req.me`.

```typescript
const verifyAccessToken: RequestHandler = (req, res, next) => {
  const token = req.cookies["__Host-auth"];
  const payload = tokenSigner.verify(token); // Verifies the JWT signature

  // Retrieves the fresh user from the database
  const me = userRepository.find(Number(payload.sub));

  if (me == null) throw new Error("User not found");

  // Refresh cookie (extends expiration)
  const freshToken = tokenSigner.signSession({ sub: me.id.toString() });
  res.cookie("__Host-auth", freshToken, cookieOptions);

  req.me = me; // Injects the user into the request

  next();
};
```

This secures the application: if a user is deleted from the database, their JWT becomes instantly invalid even if it has not expired.

### Client-side: React

Logic is centralized in `src/react/components/auth/MeContext.tsx`.

#### Login flow
1. `MagicLinkForm`: Email entry and call to `/api/auth/magic-link`.
2. `VerifyPage`: `/verify` route that retrieves the token from the URL and sends it to `/api/auth/verify`.

#### Session persistence
When the application loads, the React router (via the root route `loader` function) calls `/api/users/me`. If the cookie is present and valid, the user is retrieved and automatically injected into the `MeProvider` component.

```typescript
// src/react/routes.tsx
const routes: RouteObject[] = [
  {
    loader: async () => {
      const response = await fetch("/api/users/me");

      const me: User | null = response.ok ? await response.json() : null;

      return { me };
    },
    Component: () => {
      const { me } = useLoaderData<{ me: User | null }>();

      return (
        <MeProvider initialUser={me}>
          <Layout />
        </MeProvider>
      );
    },
  },
];
```

During SSR, the loader needs no special handling: `server.ts` patches `fetch` to resolve relative URLs against the current request and to forward its cookies to internal API calls.

## Best practices and security

1. **Single-use tokens**: once verified, the Magic Link token is marked as "consumed" in the database.
2. **Token hashing**: opaque tokens are never stored in plain text (SHA-256).
3. **HTTP-only cookies**: the session JWT is invisible to JavaScript, protecting against session theft via XSS.
4. **Trusted identity (`req.me`)**: using the `req.me` object in your controllers ensures you are handling an existing and up-to-date user.

## See also

* [[Authorization]]
* [[Security]]
