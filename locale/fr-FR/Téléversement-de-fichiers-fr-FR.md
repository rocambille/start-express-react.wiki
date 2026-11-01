**Résumé** : StartER gère les téléversements multipart via `multer`, configuré par une fabrique réutilisable. Les fichiers téléversés sont stockés hors de la racine web et servis aux seuls utilisateurs authentifiés. La protection CSRF et les tests par contrats s'appliquent aux routes de téléversement sans configuration particulière.

**Ce que vous apprendrez :**
- Ajouter une route de téléversement à un module Express
- Utiliser `createUploader()` et `deleteUploadedFile()` depuis le helper upload
- Intégrer le téléversement de fichiers dans le frontend React via `MeContext`
- Écrire des tests par contrats pour les requêtes multipart

## Fonctionnement du téléversement

Une requête de téléversement passe par cinq étapes :

1. **Soumission du client** : le frontend React envoie une requête `POST` avec un corps `FormData` et un en-tête `X-CSRF-Token`.
2. **Analyse multipart** : la requête traverse le middleware `multer`, qui valide le type MIME, applique la limite de taille, et écrit le fichier sur disque avec un nom UUID.
3. **Gestionnaire d'action** : l'action lit `req.file.filename`, supprime l'éventuel fichier précédent, puis enregistre la nouvelle URL relative en base de données.
4. **Réponse JSON** : l'endpoint retourne `201 Created` avec la nouvelle URL du fichier.
5. **Service protégé** : les requêtes vers `/uploads/avatars/...` passent par `verifyAccessToken`, puis `express.static()` les résout vers `./data/uploads/avatars/`.

### Référence API

| Méthode | Route | Statut | Corps |
|---|---|---|---|
| `POST` | `/api/users/me/avatar` | `201` | `{ avatar_url: string }` |
| `DELETE` | `/api/users/me/avatar` | `204` | *(vide)* |
| `GET` | `/uploads/avatars/:filename` | `200` | Fichier image (`401` sans session) |

Types acceptés : `image/jpeg`, `image/png`, `image/webp`, `image/gif`. Taille maximale : **2 Mo** (`400` au-delà).

## Le helper de téléversement (`src/express/helpers/upload.ts`)

### Utiliser le helper

`createUploader(options)` dans [src/express/helpers/upload.ts](https://github.com/rocambille/start-express-react/blob/main/src/express/helpers/upload.ts) retourne une instance `multer.Multer` configurée, prête à être utilisée avec Express, avec une propriété `destDir` supplémentaire contenant le chemin absolu de son dossier de téléversement. Il suit le même patron de fabrique que `createValidator()` et `createParamConverter()`.

```typescript
import { createUploader } from "../../helpers/upload";

const avatarUploader = createUploader({
  subfolder: "avatars",          // requis : dossier sous ./data/uploads/
  maxSizeBytes: 2 * 1024 * 1024, // optionnel, valeur par défaut : 2 Mo
  allowedMimeTypes: ["image/jpeg", "image/png", "image/webp", "image/gif"], // optionnel, valeurs par défaut : ces quatre types image
});
```

`deleteUploadedFile(relativeUrl?: string | null)` supprime un fichier du disque. Il n'agit que sur les URL commençant par `/uploads/` et ne fait rien si le fichier est absent : il est toujours sans danger de l'appeler, même lorsqu'aucun fichier n'a encore été téléversé :

```typescript
import { deleteUploadedFile } from "../../helpers/upload";

deleteUploadedFile(req.me.avatar_url); // sans danger si avatar_url est null
```

### Implémentation interne

Voir [src/express/helpers/upload.ts](https://github.com/rocambille/start-express-react/blob/main/src/express/helpers/upload.ts) et [la documentation de multer](https://github.com/expressjs/multer).

## Déclaration des routes et des actions

L'uploader est instancié dans le fichier de routes. C'est de l'infrastructure HTTP plutôt qu'une règle de validation, il appartient donc aux définitions de routes, et non au validateur.

```typescript
import { createUploader } from "../../helpers/upload";

const avatarUploader = createUploader({
  subfolder: "avatars",
  maxSizeBytes: 2 * 1024 * 1024,
});

router
  .route("/api/users/me/avatar")
  .all(authActions.verifyAccessToken)
  .post(avatarUploader.single("avatar"), userActions.uploadMeAvatar)
  .delete(userActions.deleteMeAvatar);
```

Les gestionnaires d'action délèguent la suppression du fichier à `deleteUploadedFile` et la persistance de l'URL au *repository* :

```typescript
const uploadMeAvatar: RequestHandler = (req, res) => {
  if (!req.file) {
    res.status(400).json({ message: "No file attached" });
    return;
  }

  const oldAvatarUrl = req.me.avatar_url;
  const newAvatarUrl = `/uploads/avatars/${req.file.filename}`;

  userRepository.updateAvatar(req.me.id, newAvatarUrl);
  deleteUploadedFile(oldAvatarUrl);

  res.status(201).json({ avatar_url: newAvatarUrl });
};

const deleteMeAvatar: RequestHandler = (req, res) => {
  const oldAvatarUrl = req.me.avatar_url;

  userRepository.updateAvatar(req.me.id, null);
  deleteUploadedFile(oldAvatarUrl);

  res.sendStatus(204);
};
```

> [!IMPORTANT]
> La chaîne passée à `single()` est le nom attendu du champ multipart. Elle doit correspondre à la clé utilisée dans `formData.append()` côté client et à l'attribut `name` de l'input fichier. Une divergence laisse silencieusement `req.file` à `undefined` sans déclencher d'erreur.

> [!NOTE]
> Les tokens CSRF sont envoyés dans l'en-tête `X-CSRF-Token` par `mutate()`, et non dans le corps du formulaire. Le middleware CSRF valide l'en-tête avant que multer ne traite le corps multipart : les routes de téléversement ne nécessitent donc aucune configuration CSRF particulière.

## Service des fichiers statiques

Les fichiers téléversés ne sont pas publics : le module qui les stocke les sert derrière son propre contrôle d'accès. Dans `src/express/modules/user/userRoutes.ts` :

```typescript
router.use(
  "/uploads/avatars",
  authActions.verifyAccessToken,
  express.static(avatarUploader.destDir, { index: false }),
);
```

Avec une session valide, une requête vers `/uploads/avatars/550e8400-e29b-...webp` correspond au fichier local `./data/uploads/avatars/550e8400-e29b-...webp`. Sans session, la réponse est `401`.

Si vous ajoutez un uploader à un autre module, déclarez sa route de la même façon, avec le contrôle d'accès dont votre ressource a besoin.

## Sécurité

### Prévention du traversement de répertoire
Les noms de fichiers fournis par le navigateur ne sont jamais utilisés. Des caractères comme `../` dans un nom de fichier pourraient écraser des fichiers arbitraires sur le disque. `crypto.randomUUID()` produit des noms de fichiers uniques et imprévisibles qui ne peuvent pas sortir du dossier cible.

### Gestion des extensions de fichier
`multer.diskStorage()` supprime les extensions par défaut. Sans extension, `express.static()` ne peut pas déterminer le type MIME et bascule sur `application/octet-stream`. Avec la directive `X-Content-Type-Options: nosniff` posée par Helmet, les navigateurs refusent d'afficher les images reçues avec ce type. La table `MIME_TO_EXTENSION` garantit à chaque fichier stocké une extension correcte.

### Validation des types MIME
Les extensions de fichier peuvent être renommées trivialement. Le callback `fileFilter` vérifie le champ `mimetype` déclaré lors de l'analyse multipart contre une liste d'autorisation explicite. Les fichiers refusés ne sont jamais écrits sur le disque.

> [!NOTE]
> `file.mimetype` provient de l'attribut `Content-Type` déclaré dans la section multipart par le client HTTP, et non d'une lecture des octets réels du fichier. Un client malveillant peut déclarer n'importe quel type MIME. Pour la configuration actuelle (service statique Node.js avec `X-Content-Type-Options: nosniff`), le risque pratique est faible : les fichiers stockés sont servis avec le type MIME issu de leur extension, et les navigateurs ne les réinterprèteront pas. En revanche, si vous ajoutez des types de fichiers présentant un risque d'exécution lors de l'affichage en ligne (SVG, HTML, PDF), une validation par lecture des octets de signature via une bibliothèque comme `file-type` devient nécessaire.

### Emplacement de stockage
Les fichiers vont dans `./data/uploads/` (exclu de Git) et non dans `src/`. Cela empêche tout fichier téléversé d'être chargé comme code applicatif.

## Intégration React avec `MeContext`

[MeContext.tsx](https://github.com/rocambille/start-express-react/blob/main/src/react/components/auth/MeContext.tsx) expose `updateMeAvatar(fileOrNull)`. Passer un `File` téléverse un nouvel avatar ; passer `null` le supprime.

`AvatarUploadForm` valide le fichier sélectionné côté client avec Zod avant toute requête réseau, ce qui produit un retour d'erreur immédiat sans aller-retour :

```tsx
import { useId, useState } from "react";
import { z } from "zod";
import type { $ZodIssue as ZodIssue } from "zod/v4/core";
import { FormError, hasError } from "../FormError";
import { useMe } from "./MeContext";

const schema = z.object({
  avatar: z
    .file()
    .min(1, "Image is required")
    .max(2_000_000, "Image is too heavy")
    .mime(
      ["image/jpeg", "image/png", "image/webp", "image/gif"],
      "Invalid file type",
    ),
});

function AvatarUploadForm() {
  const { user, updateMeAvatar } = useMe();
  const fileInputId = useId();

  const [selectedFile, setSelectedFile] = useState<File | null>(null);
  const [errors, setErrors] = useState<ZodIssue[]>([]);

  const handleFileChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const parsed = schema.safeParse({ avatar: e.target.files?.[0] });

    if (!parsed.success) {
      setErrors(parsed.error.issues);
      return;
    }

    setErrors([]);
    setSelectedFile(parsed.data.avatar);
  };

  const handleUploadAction = async () => {
    await updateMeAvatar(selectedFile);
    setSelectedFile(null);
  };

  const handleDeleteAction = async () => {
    await updateMeAvatar(null);
  };

  return (
    <form action={handleUploadAction}>
      <FormError
        issues={errors}
        name="avatar"
        id={`${fileInputId}-error`}
        aria-invalid={hasError(errors, "avatar")}
      />

      <label htmlFor={fileInputId}>Choose a new image</label>
      <input
        id={fileInputId}
        name="avatar"
        type="file"
        accept="image/jpeg,image/png,image/webp,image/gif"
        onChange={handleFileChange}
      />

      <button type="submit" disabled={!selectedFile}>
        Save Avatar
      </button>
      <button
        type="submit"
        formAction={handleDeleteAction}
        disabled={!user?.avatar_url || selectedFile != null}
      >
        Remove Avatar
      </button>
    </form>
  );
}
```

`mutate()` dans `src/react/helpers/mutate.ts` détecte automatiquement les corps `FormData`. Il omet `Content-Type` pour laisser le navigateur définir le type multipart, tout en injectant l'en-tête `X-CSRF-Token` requis.

## Tests guidés par les contrats (`tests/contracts/users.ts`)

Les routes de téléversement utilisent le même système de contrats que tous les autres endpoints. Voir [[Contrats et vérification|contrats-et-vérification-fr-FR]] pour le guide complet.

Le champ `attach` correspond à la méthode `.attach()` de supertest. `dummyImageBuffer` est un `Buffer` contenant un WEBP minimal encodé en base64, déclaré une seule fois en tête du fichier de contrats :

```typescript
const dummyImageBuffer = Buffer.from(
  "UklGRiQAAABXRUJQVlA4IBgAAAAwAQCdASoBAAEAAwA0JaQAA3AA/vuUAAA=",
  "base64",
);
```

```typescript
upload_me_avatar: {
  method: "post",
  path: "/api/users/me/avatar",
  cases: {
    as_me: {
      request: {
        jwtPayload: { sub: standardUser.id },
        attach: {
          name: "avatar",
          file: dummyImageBuffer,
          options: { filename: "avatar.webp", contentType: "image/webp" },
        },
      },
      response: {
        status: 201,
        body: {
          avatar_url: expect.stringMatching(/^\/uploads\/avatars\/.*\.webp$/),
        },
      },
    },
    invalid_file_type: {
      request: {
        jwtPayload: { sub: standardUser.id },
        attach: {
          name: "avatar",
          file: Buffer.from("plain text"),
          options: { filename: "doc.txt", contentType: "text/plain" },
        },
      },
      response: {
        status: 400,
        body: { message: expect.stringMatching(/Invalid file type/i) },
      },
    },
    no_attached_file: {
      request: { jwtPayload: { sub: standardUser.id } },
      response: {
        status: 400,
        body: { message: expect.stringMatching(/No file attached/i) },
      },
    },
    unauthorized: {
      request: { jwtPayload: null },
      response: { status: 401, body: {} },
    },
  },
},
delete_me_avatar: {
  method: "delete",
  path: "/api/users/me/avatar",
  cases: {
    as_me: {
      request: { jwtPayload: { sub: standardUser.id } },
      response: { status: 204, body: {} },
    },
    unauthorized: {
      request: { jwtPayload: null },
      response: { status: 401, body: {} },
    },
  },
},
```

## Voir aussi

* [[Authentification|authentification-fr-FR]]
* [[API Express et validation|api-express-et-validation-fr-FR]]
* [[Contrats et vérification|contrats-et-vérification-fr-FR]]
* [[Comment utiliser Zod|comment-utiliser-zod-fr-FR]]
