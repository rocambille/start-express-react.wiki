**Summary**: StartER offers a complete and secure stateless authentication implementation, based on Express and React, with a **JWT** stored in a **secure cookie**.

## The authentication process

The authentication process in StartER is based on a simple exchange:

1. The user sends their credentials (email, password)
2. The Express server verifies them
3. A **JWT token** is generated and stored in an **HTTP-only cookie**
4. The React frontend is notified of the login
5. Upon logout, the cookie is deleted

This approach ensures **security**, **simplicity**, and **consistency** between the front and back end.

## Implementation in StartER

### Server-side: Express

Authentication features are grouped together in the `auth` module:

```
src/express/modules/auth/
├── authRoutes.ts
└── authActions.ts
```

#### Main Endpoints

| Method | Route               | Main action                | Description                               |
| ------- | ------------------- | -------------------------- | ----------------------------------------- |
| POST    | `/api/users`        | `createUserAndAccessToken` | Registration (creates user and cookie)    |
| POST    | `/api/access-tokens`| `createAccessToken`        | Login (generates JWT and cookie)          |
| DELETE  | `/api/access-tokens`| `destroyAccessToken`       | Logout (deletes the cookie)               |
| GET     | `/api/me`           | `verifyAccessToken`        | Checks the JWT                            |

These routes are mounted in `src/express/modules/auth/authRoutes.ts` and `src/express/modules/user/userRoutes.ts`.

#### Registration (`createUserAndAccessToken`)

Registration creates a new user and automatically logs them in with a single request.

The `POST /api/users` route is defined in `src/express/modules/user/userRoutes.ts` and goes through three steps:

1. **Validation** (`userValidator.validate`): checks the email, password and confirmation via [Zod](https://zod.dev/)
2. **Hashing** (`authActions.hashPassword`): secures the password with Argon2id
3. **Creation** (`authActions.createUserAndAccessToken`): inserts the user in the database and generates a `__Host-auth` cookie

```typescript
router.post(
  "/api/users",
  userValidator.validate,
  authActions.hashPassword,
  authActions.createUserAndAccessToken,
);
```

On success, the server responds with a `201` status and the authentication cookie is automatically set.

#### Creating the token (`createAccessToken`)

When a user logs in:

1. The email address is retrieved from the database via `userRepository.readByEmailWithPassword`
2. The password is verified with **Argon2id**
3. If successful, a JWT is signed with [`jsonwebtoken`](https://www.npmjs.com/package/jsonwebtoken)
4. This token is stored in a secure cookie:

```typescript
const cookieOptions: CookieOptions = {
  httpOnly: true,
  secure: true,
  sameSite: "strict",
  maxAge: 60 * 60 * 1000, // 1 hour
};

res.cookie("__Host-auth", token, cookieOptions);
```

> [!NOTE]
> The `__Host-` prefix is a security convention that forces the browser to send the cookie only over HTTPS, with `Path=/`, and without a `Domain` attribute. This prevents a compromised subdomain from manipulating the cookie. More details on the [[Security|security-en-US]] page.

The cookie is thus inaccessible to client JavaScript, preventing XSS attacks.

#### Logout (`destroyAccessToken`)

The server simply deletes the cookie:

```typescript
res.clearCookie("__Host-auth", cookieOptions);
res.sendStatus(204);
```

#### Token verification (`verifyAccessToken`)

Some routes require a logged-in user.
The `verifyAccessToken` middleware:

1. Reads the `__Host-auth` cookie
2. Checks the validity of the JWT
3. Adds the decoded payload to `req.auth`
4. Rejects the request (`401`) if the token is invalid

```typescript
const token = req.cookies["__Host-auth"];

req.auth = jwt.verify(token, appSecret);

next();
```

This allows subsequent middlewares to access `req.auth.sub` to identify the logged in user.

### Client-side: React

On the React side, the authentication logic is centralized in a context:
`src/react/components/auth/AuthContext.tsx`.

This context provides:

* `user`: the current user
* `check()`: indicates whether the user is logged in
* `login(credentials)`: login
* `logout()`: logout
* `register(credentials)`: registration

> [!NOTE]
> See the [full code](https://github.com/rocambille/start-express-react/blob/main/src/react/components/auth/AuthContext.tsx) for details.

#### Login

```typescript
fetch("/api/access-tokens", {
  method: "post",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify(credentials),
})
  .then((response) => {
    if (response.status === 201) {
      return response.json();
    }
  })
  .then((user: User) => {
    setUser(user);
  });
```

The authentication cookie is automatically managed by the browser.

#### Logout

```typescript
fetch("/api/access-tokens", {
  method: "delete",
}).then((response) => {
  if (response.status === 204) {
    setUser(null);
  }
});
```

#### User interface

The `AuthForm` component dynamically displays:

* `LoginRegisterForm` if the user is not logged in
* `LogoutForm` if the user is logged in

```tsx
function AuthForm() {
  const auth = useAuth();

  return auth.check() ? <LogoutForm /> : <LoginRegisterForm />;
}
```

With context, this component is integrated into the main layout `src/react/components/Layout.tsx`:

```tsx
<AuthProvider>
  <header>
    <NavBar />
    <BurgerMenu>
      <AuthForm />
    </BurgerMenu>
  </header>
  <main>{children}</main>
</AuthProvider>
```

This makes the authentication context available throughout the application.

### Session persistence

Authentication with HTTP-only cookies already allows server-side session persistence.
However, without a restore mechanism, the **React state** (`user`) is lost after a page reload.
To solve this problem, StartER integrates a `/api/me` endpoint and automatic loading of user information into the authentication context (`AuthContext`).

#### `/api/me` endpoint on the Express side

The `/api/me` endpoint is used to retrieve the information of the currently authenticated user.
It relies on the presence of the `__Host-auth` cookie, verified and decoded by the `verifyAccessToken` middleware.

In `src/express/modules/auth/authRoutes.ts`:

```typescript
router.get("/api/me", authActions.verifyAccessToken, authActions.readMe);
```

And in `src/express/modules/auth/authActions.ts`:

```typescript
const readMe: RequestHandler = async (req, res) => {
  const me = await userRepository.read(Number(req.auth.sub));

  res.json(me);
};
```

This route returns the user information (id, email) corresponding to the identifier (`sub`) contained in the JWT token.

So, even after a browser restart or page refresh, the client can retrieve session information from the server.

#### React-side session restoration

The authentication context (`AuthContext`) automatically queries `/api/me` when the component is mounted to restore the `user` state if the authentication cookie is still valid.

```typescript
useEffect(() => {
  fetch("/api/me")
    .then((response) => {
      if (response.status === 200) {
        return response.json();
      }
    })
    .then((user: User) => {
      setUser(user);
    });
}, []);
```

This effect allows the login to persist across page reloads without requiring reauthentication.

#### Summary

1. When you log in or register, the server creates a `__Host-auth` cookie containing a signed JWT token.
2. This cookie is automatically sent by the browser with each request.
3. When the React application is mounted, the `AuthContext` calls `/api/me` to restore the current user from the token.
4. If the token has expired or is invalid, the request returns a `401`, and `user` remains `null`.

In short: the cookie persists in the browser, Express verifies it, React restores the state via `/api/me`.

## Best practices and Use cases

1. **Use HTTP-only cookies**: prevents all JavaScript access to the JWT
2. **Follow the [OWASP recommendations for password hashing](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)**: at the time of writing, Argon2id with a minimum configuration of 19 MB of memory, an iteration count of 2, and 1 degree of parallelism.
3. **Configure `secure: true` and `sameSite: "strict"`**: protects against CSRF attacks
4. **Limit token lifetime (`expiresIn: "1h"`)**: a stolen token can only be exploited while it remains valid. A short lifespan reduces the attack window.
5. **Always verify tokens on the server side** before accessing protected resources: a JWT can be tampered with client-side. Only server-side signature verification guarantees the token's authenticity.

## See also

* [[Security|Security-en-US]]
* [[A single server|A-single-server-en-US]]
