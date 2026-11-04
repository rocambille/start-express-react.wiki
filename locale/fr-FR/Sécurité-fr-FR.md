**Résumé** : StartER met en place les protections essentielles pour sécuriser votre application web contre les failles courantes (CSRF, XSS, attaques par force brute).

**Ce que vous apprendrez :**
- Comment fonctionne la protection CSRF par double-submit cookie
- Identifier les en-têtes de sécurité définis par Helmet
- Comprendre les attributs de sécurité des cookies et leur rôle

## Les concepts de sécurité

La sécurité web est un domaine vaste, et il est normal de se sentir dépassé au début. L'objectif de StartER n'est pas de tout couvrir, mais de vous équiper avec un socle solide et de vous aider à comprendre pourquoi ces protections existent.

> [!TIP]
> Si vous découvrez ces concepts, lisez cette page dans l'ordre : chaque section s'appuie sur les précédentes. Les termes techniques sont définis dans le [[Glossaire technique|glossaire-technique-fr-FR]].

## Implémentation dans StartER

StartER intègre plusieurs middlewares de sécurité dans `server.ts`, activés avant toute route :

### Helmet

[Helmet](https://helmetjs.github.io/) configure automatiquement des en-têtes HTTP de sécurité comme `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`, et `Content-Security-Policy`.

```typescript
app.use(helmet({ contentSecurityPolicy: false }));
app.use((req, res, next) => {
  if (!isProduction) {
    return next();
  }

  const nonce = crypto.randomBytes(16).toString("base64");
  res.locals.cspNonce = nonce;

  contentSecurityPolicy({
    directives: {
      scriptSrc: ["'self'", `'nonce-${nonce}'`],
    },
  })(req, res, next);
});
```

> [!NOTE]
> La Content-Security-Policy est **désactivée en développement** car le serveur Vite utilise des WebSockets et l'évaluation dynamique de modules, ce qui est bloqué par la CSP par défaut de Helmet. En production, la CSP reprend les valeurs par défaut de Helmet, avec un nonce par requête ajouté à `script-src` pour autoriser les scripts de la page rendue côté serveur.

### Rate limiting

[`express-rate-limit`](https://www.npmjs.com/package/express-rate-limit) protège contre les attaques par force brute et les abus, en production uniquement :

```typescript
if (isProduction) {
  const limiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15 minutes
    limit: 100, // max 100 requêtes par fenêtre
  });

  app.use(limiter);
}
```

Cette configuration est volontairement simple et doit être ajustée selon les besoins du déploiement.

### Cookie parser

[`cookie-parser`](https://www.npmjs.com/package/cookie-parser) est enregistré dans `src/express/routes.ts`. Il analyse les cookies des requêtes entrantes et les rend accessibles via `req.cookies`. Ce middleware est indispensable pour l'authentification (cookie `__Host-auth`) et la validation CSRF (cookie `__Host-x-csrf-token`).

### Compression

En production uniquement, [`compression`](https://www.npmjs.com/package/compression) est activée pour réduire la taille des pages et des fichiers statiques (elle est montée après les routes de l'API, dont les réponses ne sont donc pas compressées) :

```typescript
if (isProduction) {
  const compression = (await import("compression")).default;
  app.use(compression());
}
```

### CSRF (Cross-Site Request Forgery)

Dans l'architecture de StartER :

* l'API est **stateless**,
* le serveur ne maintient **aucune session côté back**,
* StartER ne configure pas explicitement CORS. Par défaut, **aucune requête cross-site n'est autorisée**, car le serveur ne renvoie aucun `Access-Control-Allow-Origin`.
* le front est servi sur le même domaine que le back : c'est **le seul domaine autorisé à communiquer avec l'API**,
* les cookies sont en `SameSite=strict`.

Cela bloque déjà la majorité des attaques CSRF classiques, puisqu'un site tiers ne peut ni envoyer les cookies stricts, ni interagir avec l'API.

StartER utilise une protection additionnelle, notamment pour les requêtes mutatives (POST, PUT, PATCH, DELETE) : le pattern **Client-Side Double-Submit**.

> [!TIP]  
> Le pattern est particulièrement bien expliqué dans [la FAQ du package `csrf-csrf`](https://github.com/Psifi-Solutions/csrf-csrf/blob/main/FAQ.md), avec d'autres éléments de réponse sur les attaques CSRF, la nécessité ou non de mettre en place des protections...
>
> Le pattern est également mentionné entre autres dans [la documentation de Symfony](https://symfony.com/doc/current/security/csrf.html#generating-csrf-token-using-javascript).
>
> Pour compléter sur le sujet, nous vous recommandons de lire [la documentation de l'OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html).

#### Génération d'un jeton côté client

Le front génère un jeton CSRF par l'utilitaire `csrfToken()` dans [`src/react/helpers/mutate.ts`](https://github.com/rocambille/start-express-react/blob/main/src/react/helpers/mutate.ts) :

* le jeton est stocké dans un cookie `__Host-x-csrf-token` (voir la [documentation de l'OWASP sur le préfixe `__Host-`](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html#using-cookies-with-host-prefixes-to-identify-origins)),
* il expirera au bout de **30 secondes**,
* mais chaque utilisation **prolonge son expiration**, reproduisant le comportement d'un cookie de session côté client,
* aucun stockage serveur n'est nécessaire.

Ce mécanisme permet de dire "la session CSRF est active tant qu'il y a de l'activité", tout en ayant un timeout explicite pour éviter les jetons périmés conservés trop longtemps.

Chaque requête mutative inclut un en-tête contenant la même valeur que celle stockée dans le cookie : c'est le "double-submit".

```text
  Requête légitime (même origine)

  Navigateur (React)                     Serveur Express
     │                                        │
     │  1. Générer un jeton aléatoire         │
     │     csrfToken() dans mutate.ts         │
     │                                        │
     │  2. Stocker dans le cookie             │
     │     __Host-x-csrf-token=abc123         │
     │     (SameSite=strict, expiration 30s)  │
     │                                        │
     │  3. Envoyer la requête mutative        │
     │     POST /api/items                    │
     │     Cookie: __Host-x-csrf-token=abc123 │
     │     Header: x-csrf-token: abc123       │
     │     Body: { title: "..." }             │
     │───────────────────────────────────────>│
     │                                        │
     │                  4. Comparer :         │
     │                    cookie === header ? │
     │                    abc123 === abc123   │
     │                    ✓ Identiques → OK   │
     │                                        │
     │  201 Created                           │
     │<───────────────────────────────────────│
```

```text
  Requête malveillante (cross-site)

  Site attaquant (evil.com)               Serveur Express
     │                                        │
     │  POST /api/items                       │
     │  Header: x-csrf-token: guess123        │
     │  (Pas de cookie : SameSite=strict      │
     │   bloque l'envoi)                      │
     │───────────────────────────────────────>│
     │                                        │
     │                    cookie === header ? │
     │                    ∅ === guess123      │
     │                    ✗ Non concordant    │
     │                                        │
     │  401 Unauthorized                      │
     │<───────────────────────────────────────│
```

#### Vérification côté serveur

Le serveur :

1. intercepte les requêtes POST/PUT/PATCH/DELETE,
2. lit le cookie `__Host-x-csrf-token`,
3. compare avec l'en-tête `x-csrf-token`,
4. répond avec le statut `401` en cas d'absence du header ou d'incohérence entre le header et le cookie.

> [!NOTE]
> **Pourquoi 401 et non 403 ?** Utiliser `401` rend les échecs CSRF indistinguables des échecs d'authentification JWT. Si le serveur retournait `403`, un attaquant saurait que son JWT est valide et que seul le jeton CSRF pose problème. Un `401` uniforme ne révèle rien sur ce qui a spécifiquement échoué. C'est un choix de sécurité délibéré.

Le serveur reste entièrement stateless : il compare simplement deux valeurs transmises par le client, sans maintenir de session ni stocker de token côté back.

Cette approche est acceptable tant que :

* L'API n'est pas exposée à des tiers (pas de cross-site autorisé).
* `SameSite=strict` élimine la possibilité qu'un site tiers envoie les cookies nécessaires.

#### Tester l'API hors du navigateur (REST Client VS Code, cURL, Postman)

Lors du test des endpoints d'API mutables (`POST`, `PUT`, `PATCH`, `DELETE`) en dehors d'un navigateur web, vous devez fournir des jetons CSRF identiques dans les cookies et les en-têtes pour éviter une erreur `401 Unauthorized`. Si l'endpoint requiert une authentification, vous devez également transmettre le cookie de session `__Host-auth`.

Voyons ensemble une séquence de requêtes HTTP brutes RFC 7230, compatibles avec l'extension **VS Code REST Client** (fichiers `.http`), Postman, Insomnia, Thunder Client et `curl`.

##### Cycle de création complet en 3 étapes (format `.http`)

Vous pouvez créer un fichier `api.http` dans votre espace de travail VS Code et exécuter cette séquence complète d'authentification et de création d'élément :

```http
### ----------------------------------------------------------------------------
### Étape 1 : Demander un lien magique (Magic Link)
### ----------------------------------------------------------------------------
POST http://localhost:5173/api/auth/magic-link
Content-Type: application/json
X-CSRF-Token: test-csrf-token
Cookie: __Host-x-csrf-token=test-csrf-token

{
  "email": "dev@example.com"
}

# --- Réponse attendue ---
# HTTP/1.1 204 No Content
# Remarque : Consultez la console de votre terminal pour récupérer le jeton généré !


### ----------------------------------------------------------------------------
### Étape 2 : Vérifier le jeton et recevoir le cookie de session
### ----------------------------------------------------------------------------
POST http://localhost:5173/api/auth/verify
Content-Type: application/json
X-CSRF-Token: test-csrf-token
Cookie: __Host-x-csrf-token=test-csrf-token

{
  "token": "REMPLACER_PAR_LE_JETON_DU_TERMINAL"
}

# --- Réponse attendue ---
# HTTP/1.1 201 Created
# Set-Cookie: __Host-auth=eyJhbGci...; Path=/; Secure; HttpOnly; SameSite=Strict
# Content-Type: application/json
# { "id": 2, "email": "dev@example.com", "name": "dev", "avatar_url": null }


### ----------------------------------------------------------------------------
### Étape 3 : Créer un élément (Authentifié + Protégé CSRF)
### ----------------------------------------------------------------------------
POST http://localhost:5173/api/items
Content-Type: application/json
X-CSRF-Token: test-csrf-token
Cookie: __Host-x-csrf-token=test-csrf-token; __Host-auth=REMPLACER_PAR_VALEUR_COOKIE_JWT

{
  "title": "Mon nouvel élément via Client HTTP"
}

# --- Réponse attendue ---
# HTTP/1.1 201 Created
# Content-Type: application/json
# { "insertId": 3 }
```

##### Commande `curl` équivalente

Pour les utilisateurs du terminal, voici l'équivalent cURL pour effectuer une requête POST mutative :

```bash
CSRF_TOKEN="test-csrf-token"

curl -X POST http://localhost:5173/api/items \
  -H "Content-Type: application/json" \
  -H "x-csrf-token: $CSRF_TOKEN" \
  -b "__Host-x-csrf-token=$CSRF_TOKEN; __Host-auth=VOTRE_COOKIE_JWT" \
  -d '{"title": "Mon nouvel élément via cURL"}'
```

### Protection contre le XSS

L'essentiel des protections XSS repose sur le front :

* aucune interpolation non sécurisée n'est faite dans le DOM,
* React empêche par défaut les injections HTML,
* StartER n'utilise [`dangerouslySetInnerHTML`](https://react.dev/reference/react-dom/components/common#dangerously-setting-the-inner-html) nulle part.

Du côté backend :

* les réponses JSON sont servies avec un `Content-Type: application/json`, ce qui empêche leur interprétation comme du HTML ou du JavaScript exécutable,
* toutes les données stockées en base sont traitées comme du contenu opaque côté front.

#### Conseils supplémentaires

Pour les projets qui souhaitent aller plus loin :

* personnaliser la [Content-Security-Policy (CSP)](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) activée par Helmet en production,
* n'autoriser que des sources explicites pour les scripts et styles.

> [!TIP]
> StartER part de la CSP par défaut de Helmet et y ajoute un nonce pour les scripts. Consultez la [documentation de Helmet](https://helmetjs.github.io/) pour personnaliser les directives selon vos besoins.

### Cookies, authentification et intégrité

StartER utilise deux cookies principaux :

* `__Host-auth` : jeton JWT signé, portant l'identité utilisateur
* `__Host-x-csrf-token` : jeton CSRF éphémère renouvelé côté client

Les deux sont :

* en `SameSite=strict`
* en `Path=/`
* préfixés avec `__Host-` (voir la [documentation de l'OWASP sur les préfixes de cookies](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html#using-cookies-with-host-prefixes-to-identify-origins))

Le cookie `__Host-auth` est en `HttpOnly`, ce qui le rend inaccessible par du code JS côté client. Ce n'est pas le cas pour le jeton CSRF qui est écrit côté client.

#### Jeton d'accès (JWT)

Le JWT stocké en cookie ne représente pas une session mais une **attestation signée**. Le jeton et son cookie expirent tous deux après 7 jours, avec une fenêtre glissante : chaque requête authentifiée émet un nouveau jeton, donc un utilisateur actif reste connecté. Cela équilibre sécurité et expérience utilisateur dans le modèle d'authentification par lien magique.

Le JWT n'est **pas chiffré**, uniquement signé. Il contient des données qui sont lisibles par le client, mais protégées contre la modification.

Points importants :

* le serveur ne stocke pas d'état de session,
* il n'y a pas de révocation côté serveur : le logout supprime le cookie dans le navigateur, mais une copie du jeton reste valide jusqu'à son expiration (7 jours au plus). Pour invalider tous les jetons d'un coup, changez `APP_SECRET`.

## Bonnes pratiques et cas d'usage

### Pas de cookies cross-site

StartER ne sert **aucun** contenu depuis un domaine tiers, ni depuis un sous-domaine différent.
Cela réduit drastiquement les risques CSRF ainsi que les attaques liées aux requêtes provenant d'autres sites.

### API stateless

L'absence de session côté serveur limite les risques de :

* session fixation,
* cleanup incomplet,
* dépassement de mémoire pour suivi de sessions longues.

### Pas d'upload direct non contrôlé

StartER gère le téléversement des avatars avec un helper dédié : les fichiers sont validés (type, taille), stockés hors du document root et servis aux seuls utilisateurs authentifiés. Voir [[Téléversement de fichiers|téléversement-de-fichiers-fr-FR]].

Tout nouveau téléversement doit suivre les mêmes règles.

### En-têtes HTTP

Helmet configure automatiquement les en-têtes de sécurité essentiels. En complément, le serveur de production (Caddy, Nginx ou autre) peut être configuré pour renforcer ces en-têtes :

* `Strict-Transport-Security` pour forcer l'usage du HTTPS.
* `X-Content-Type-Options: nosniff` afin d'empêcher le navigateur d'interpréter un fichier sous un autre type MIME.
* L'intégration dans une iframe est bloquée via `X-Frame-Options: DENY`.
* Les informations transmises par le header `Referer` sont restreintes grâce à `Referrer-Policy: strict-origin-when-cross-origin`.

### Gestion des erreurs et messages de sécurité

Les erreurs renvoyées par le back sont volontairement sobres :

* `400` pour les requêtes mal formées,
* `401` pour les problèmes d'authentification,
* `403` pour les problèmes d'autorisation,
* `500` pour les erreurs non gérées côté serveur,
* pas de message détaillé exposant la nature de la défaillance (token manquant, signature invalide, cookie expiré...).

Le front affiche ensuite des messages clairs pour l'utilisateur sans révéler d'informations sensibles.

### Recommandations additionnelles

#### Journalisation

Il est recommandé de logger côté serveur les erreurs `401`/`403`, ce qui inclut :

* les échecs d'authentification,
* les tentatives d'accès non authentifiées,
* les accès interdits.

#### Surveillance des mutations

Les requêtes mutatives (PUT, POST, PATCH, DELETE) devraient être systématiquement loggées avec :

* timestamp,
* utilisateur authentifié,
* endpoint appelé.

#### Rotation des clés JWT

Un mécanisme périodique (mensuel / trimestriel) est recommandé pour prévenir :

* la fuite éventuelle d'une clé,
* la persistance de tokens anciens signés avec une clé obsolète.

## Voir aussi

* [[Authentification|authentification-fr-FR]]
* [[Autorisation|autorisation-fr-FR]]
