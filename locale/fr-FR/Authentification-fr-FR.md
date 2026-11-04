**Résumé** : StartER propose une implémentation complète et sécurisée d'authentification sans mot de passe (**Magic Link**), basée sur des jetons opaques stockés en base de données et un **JWT** de session stocké dans un **cookie sécurisé**.

**Ce que vous apprendrez :**
- Comprendre le flux d'authentification par lien magique
- Identifier comment les JWT sont stockés et vérifiés via des cookies sécurisés
- Utiliser `req.me` pour accéder à l'utilisateur courant dans vos propres modules

## Le fonctionnement de l'authentification

Le processus dans StartER repose sur un lien de connexion envoyé par email :

1. L'utilisateur saisit son email.
2. Le serveur génère un **jeton opaque** (random bytes), le hache, le stocke en base et envoie le lien par email via SMTP (ou l'affiche dans le terminal en développement).
3. L'utilisateur clique sur le lien, arrivant sur une page de vérification.
4. Le serveur vérifie la validité du jeton (non expiré, non consommé).
5. Un **token JWT** de session est généré et stocké dans un **cookie HTTP-only**.
6. Le frontend React est informé de la connexion via le hook `useMe()`.

```text
  Navigateur                 Serveur Express             Base de données
     │                            │                          │
     │  POST /auth/magic-link     │                          │
     │  { email }                 │                          │
     │───────────────────────────>│                          │
     │                            │  Chercher ou créer       │
     │                            │  l'utilisateur           │
     │                            │─────────────────────────>│
     │                            │<─────────────────────────│
     │                            │                          │
     │                            │  Stocker le hash du jeton│
     │                            │─────────────────────────>│
     │                            │                          │
     │                            │  Envoyer l'email ───────────>>
     │                            │                          │
     │  204 No Content            │                          │
     │<───────────────────────────│                          │
     │                            │                          │
     │  L'utilisateur clique      │                          │
     │  sur le lien               │                          │
     │                            │                          │
     │  POST /auth/verify         │                          │
     │  { token }                 │                          │
     │───────────────────────────>│                          │
     │                            │  Comparer le hash        │
     │                            │─────────────────────────>│
     │                            │  ✓ Valide, non expiré    │
     │                            │<─────────────────────────│
     │                            │                          │
     │  Set-Cookie:               │                          │
     │  __Host-auth=<JWT>         │                          │
     │<───────────────────────────│                          │
     │                            │                          │
     │  GET /users/me             │                          │
     │  Cookie: __Host-auth       │                          │
     │───────────────────────────>│                          │
     │                            │  Vérifier le JWT,        │
     │                            │  charger l'utilisateur   │
     │                            │─────────────────────────>│
     │  { id, email, name }       │                          │
     │<───────────────────────────│                          │
```

## Implémentation dans StartER

### Côté serveur : Express

Les fonctionnalités d'authentification sont regroupées dans le module `auth` :

```
src/express/modules/auth/
├── authActions.ts    (Logique métier et middleware)
├── authRepository.ts (Accès aux jetons en base)
└── authRoutes.ts     (Définition des endpoints)
```

#### Endpoints principaux

| Méthode | Route                   | Action                   | Description                                  |
| ------- | ----------------------- | ------------------------ | -------------------------------------------- |
| POST    | `/api/auth/magic-link`  | `sendMagicLink`          | Envoie le lien de connexion par email        |
| POST    | `/api/auth/verify`      | `verifyMagicLink`        | Vérifie le jeton opaque et pose le cookie    |
| POST    | `/api/auth/logout`      | `destroyAccessToken`     | Déconnexion (supprime le cookie)             |
| GET     | `/api/users/me`         | `readMe`                 | Renvoie l'utilisateur connecté (`req.me`)    |

#### Envoi du lien (`sendMagicLink`) et stratégie d'email hybride

Lorsqu'un utilisateur demande un lien, le serveur cherche ou crée l'utilisateur, génère un jeton aléatoire sécurisé, puis stocke son hachage SHA-256 en base.

Afin de faciliter le développement local sans imposer la configuration immédiate d'un outil comme Docker ou Mailpit, StartER adopte une approche d'**email hybride** :

* **En développement** : si la variable `SMTP_URL` n'est pas définie dans votre `.env`, le lien magique de connexion ne sera pas envoyé par email, mais sera **affiché dans la console** de votre terminal. Vous pourrez cliquer dessus pour vous connecter.
* **En production** : la variable `SMTP_URL` devient obligatoire. Le serveur refusera de démarrer sans elles pour s'assurer que l'application est bien capable de relayer les emails aux véritables utilisateurs.

```typescript
const magicLink = `${trustedBaseUrl}/verify?token=${rawToken}`;

if (transporter) {
  // Le transporteur a pu être configuré avec la variable SMTP_URL du .env
  await transporter.sendMail({
    from: "starter@mail.com",
    to: email,
    subject: "Lien de connexion",
    html: `<a href="${magicLink}">Cliquez ici pour vous connecter</a>`,
  });
} else {
  // Fallback de développement : affiche le lien dans la console
  console.info(`Magic Link for ${email}:`);
  console.info(magicLink);
}
```

##### Configuration du serveur SMTP pour la production

StartER utilise [Nodemailer](https://nodemailer.com/) sous le capot. En production, configurez la variable `SMTP_URL` dans votre fichier `.env` au format d'URL standard (`smtp://[utilisateur:mot_de_passe@]hote:port` ou `smtps://...`).

Voici des exemples de configuration prêtes à l'emploi pour les fournisseurs d'emails populaires :

```bash
# 1. Docker local / Mailpit
SMTP_URL=smtp://localhost:1025

# 2. Resend (https://resend.com)
SMTP_URL=smtp://resend:re_123456789@smtp.resend.com:587

# 3. SendGrid
SMTP_URL=smtp://apikey:SG.votre_cle_api@smtp.sendgrid.net:587

# 4. Mailgun
SMTP_URL=smtp://postmaster%40vouredomaine.com:votre_mot_de_passe@smtp.mailgun.org:587

# 5. SMTP sécurisé personnalisé (TLS / Port 465)
SMTP_URL=smtps://utilisateur%40example.com:mot_de_passe_app@smtp.gmail.com:465
```

> [!IMPORTANT]
> **Contrôle d'échec rapide (fail-fast)** : Lorsque `NODE_ENV=production`, `src/env/server.ts` rend `SMTP_URL` obligatoire via le schéma Zod. Si `SMTP_URL` est omise ou invalide en production, le serveur refuse immédiatement de démarrer au lancement pour éviter tout échec silencieux lors de l'envoi des liens magiques.

##### Signature d'emails DKIM pour la délivrabilité

Pour éviter que les liens magiques de connexion ne soient classés dans les courriers indésirables (spams), StartER prend en charge la signature cryptographique [DKIM (DomainKeys Identified Mail)](https://nodemailer.com/dkim/) via Nodemailer.

Configurez DKIM dans votre fichier `.env` :

```bash
# Chemin vers votre fichier de clé privée PEM OU chaîne PEM directe commençant par -----BEGIN
DKIM_PRIVATE_KEY=/etc/ssl/dkim/private.key

# Surcharges optionnelles :
# DKIM_DOMAIN=example.com     # Par défaut : nom d'hôte de SMTP_URL (sans le préfixe mail./smtp.)
# DKIM_SELECTOR=mail          # Par défaut : "mail"
```

> [!TIP]
> **Générer une paire de clés DKIM** :
> Vous pouvez générer une paire de clés RSA 2048 bits avec OpenSSL :
> ```bash
> openssl genrsa -out dkim-private.pem 2048
> openssl rsa -in dkim-private.pem -pubout -out dkim-public.pem
> ```
> Publiez ensuite la clé publique dans les DNS de votre domaine sous forme d'enregistrement `TXT` à l'adresse `<selector>._domainkey.<domaine>` (ex : `mail._domainkey.example.com`).

#### Vérification et session (`verifyMagicLink`)

Lorsque l'utilisateur clique sur le lien :
1. Le client envoie le jeton au serveur.
2. Le serveur compare le hachage reçu avec celui en base.
3. Si valide, il génère un JWT de session et le place dans un cookie sécurisé :

```typescript
const sessionTimeoutMs = 7 * 24 * 60 * 60 * 1000; // 7 jours

const cookieOptions: CookieOptions = {
  httpOnly: true,
  secure: true,
  sameSite: "strict",
  maxAge: sessionTimeoutMs,
};

res.cookie("__Host-auth", sessionToken, cookieOptions);
```

#### Middleware `verifyAccessToken` et `req.me`

Certaines routes nécessitent d'identifier l'utilisateur. StartER injecte l'**entité User complète** dans `req.me`.

```typescript
const verifyAccessToken: RequestHandler = (req, res, next) => {
  const token = req.cookies["__Host-auth"];
  const payload = tokenSigner.verify(token); // Vérifie la signature du JWT

  // Récupère l'utilisateur à jour depuis la base de données
  const me = userRepository.find(Number(payload.sub));

  if (me == null) throw new Error("User not found");

  // Rafraîchit le cookie (prolonge la durée de validité)
  const freshToken = tokenSigner.signSession({ sub: me.id.toString() });
  res.cookie("__Host-auth", freshToken, cookieOptions);

  req.me = me; // Injecte l'utilisateur dans la requête

  next();
};
```

Cela sécurise l'application : si un utilisateur est supprimé de la base, son JWT devient instantanément invalide même s'il n'a pas expiré.

### Côté client : React

La logique est centralisée dans `src/react/components/auth/MeContext.tsx`.

#### Flux de connexion

1. `MagicLinkForm` : Saisie de l'email et appel à `/api/auth/magic-link`.
2. `VerifyPage` : Route `/verify` qui récupère le token dans l'URL et l'envoie à `/api/auth/verify`.

#### Persistance de la session

Au chargement de l'application, le routeur React (via la fonction `loader` de la route racine) appelle `/api/users/me`. Si le cookie est présent et valide, l'utilisateur est récupéré et automatiquement injecté dans le composant `MeProvider`.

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

Pendant le SSR, le loader n'a rien de particulier à faire : `server.ts` patche `fetch` pour résoudre les URL relatives par rapport à la requête en cours et transmettre ses cookies aux appels internes à l'API.

## Bonnes pratiques et sécurité

1. **Jetons à usage unique** : une fois vérifié, le jeton de Magic Link est marqué comme "consommé" en base de données.
2. **Hachage des jetons** : les jetons opaques ne sont jamais stockés en clair (SHA-256).
3. **Cookies HTTP-only** : le JWT de session est invisible pour le JavaScript, protégeant contre les vols de session via XSS.
4. **Trusted Identity (`req.me`)** : utiliser l'objet `req.me` dans vos controllers garantit que vous manipulez un utilisateur existant et à jour.

## Voir aussi

* [[Autorisation|autorisation-fr-FR]]
* [[Sécurité|sécurité-fr-FR]]
