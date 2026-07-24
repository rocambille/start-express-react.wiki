**Résumé** : Zod est une bibliothèque de validation de schéma et de déclaration de type. StartER l'utilise pour garantir l'intégrité des données à la fois dans le backend (API) et le frontend (Formulaires).

**Ce que vous apprendrez :**
- Utiliser les schémas Zod pour la validation d'entrée et le parsing de sortie
- Comprendre comment Zod s'intègre aux validateurs Express et aux repositories
- Créer des règles de validation personnalisées pour vos propres ressources

## Validation côté React

Dans StartER, les formulaires récupèrent les données avec l'objet natif `FormData`. Avant d'envoyer ces données ou d'appeler l'action, utilisez Zod pour vous assurer que les données sont valides.

Dans vos composants (par exemple `ItemForm.tsx`), définissez votre schéma :

```tsx
import { z } from "zod";

const itemSchema = z.object({
  title: z.string().min(1, "Le titre est requis"),
});
```

Puis, utilisez-le lors de la soumission dans `action={}` :

```tsx
import { useState } from "react";
import { z } from "zod";
import type { $ZodIssue as ZodIssue } from "zod/v4/core";
import { FormError, hasError } from "../FormError";

// ...

const [errors, setErrors] = useState<ZodIssue[]>([]);

<form
  action={(formData) => {
    const title = formData.get("title")?.toString() ?? "";

    // 1. Validation avec Zod
    const parsed = itemSchema.safeParse({ title });

    if (!parsed.success) {
      // Afficher les erreurs en ligne sous chaque champ
      setErrors(parsed.error.issues);
      return;
    }

    // 2. Les données sont validées (parsed.data) et typées
    setErrors([]);
    action(parsed.data);
  }}
>
  <input
    // undefined omet l'attribut ; false afficherait un style "valide" prématurément
    aria-invalid={hasError(errors, "title") || undefined}
    aria-describedby="title-error"
  />
  <FormError issues={errors} name="title" id="title-error" />
</form>
```

> [!NOTE]
> La validation HTML native (ex : `type="email"`, `required`) s'exécute **avant** JavaScript. Si le navigateur rejette la saisie au niveau HTML, le callback `action` ne s'exécute jamais et `<FormError>` ne se déclenche pas. C'est un comportement attendu : les deux couches de validation sont complémentaires, pas redondantes. Zod capture les contraintes que le HTML ne peut pas exprimer (comme `min(1)` sur un champ texte sans `required`).

## Validation côté Express

Côté backend, les middlewares Express utilisent Zod pour intercepter les requêtes HTTP invalides avant qu'elles n'atteignent vos actions.

Dans votre module (par exemple `itemValidator.ts`), ajoutez un schéma métier et créez un middleware de validation. Vous pouvez le faire "à la main" (voir ci-dessous) ou utiliser le helper `createValidator` de `src/express/helpers/validation.ts` (voir le "tip" juste après).

```typescript
import { z } from "zod";
import type { RequestHandler } from "express";

// Définition du schéma métier

const itemSchema = z.object({
  title: z.string().max(255, "Le titre ne doit pas dépasser 255 caractères"),
});

// Middleware de validation

const validate: RequestHandler = (req, res, next) => {
  const parsed = itemSchema.safeParse(extract(req));

  if (!parsed.success) {
    const { issues } = parsed.error;

    res.status(400).json(issues);

    return;
  }

  // Injecte les données validées en remplaçant req.body pour l'action suivante
  req.body = parsed.data;

  next();
};

export default { validate };
```

> [!TIP]
>
> Vous pouvez aussi utiliser le helper `createValidator` de `src/express/helpers/validation.ts`. Le code :
>
> ```typescript
> // Middleware de validation
> const validate: RequestHandler = (req, res, next) => {
>   const parsed = itemSchema.safeParse(extract(req));
>
>   if (!parsed.success) {
>     const { issues } = parsed.error;
>
>     res.status(400).json(issues);
>
>     return;
>   }
>
>   // Injecte les données validées en remplaçant req.body pour l'action suivante
>   req.body = parsed.data;
>
>   next();
> };
>
> export default { validate };
> ```
> Devient :
> ```typescript
> // Middleware de validation avec le helper
> import { createValidator } from "../../helpers/validation";
>
> export default createValidator(itemSchema);
> ```
>
> C'est la méthode recommandée dans StartER.

Puis insérez ce middleware dans vos déclarations de routes API (dans `itemRoutes.ts`) :

```typescript
import { validateItem } from "./itemValidator";
import itemActions from "./itemActions";

// Le middleware de validation s'exécute AVANT l'action `add`
router.post("/api/items", validateItem, itemActions.add);
```

## Validation de sortie dans les Repositories

Alors que les Validators (Schéma d'entrée) appliquent des règles métier sur les données entrantes, les Repositories utilisent Zod pour la **Validation de sortie** (Schéma de sortie).

En liant un schéma Zod à un type TypeScript (`z.ZodType<Item>`), nous transtypons en toute sécurité les primitives brutes provenant de SQLite sans utiliser d'assertions `as Type`.

> [!IMPORTANT]
> Gardez vos schémas d'entrée (Validators) et vos schémas de sortie (Repositories) strictement séparés. Le schéma du Repository ne doit PAS appliquer de contraintes comme `.min(1)`, il garantit uniquement que la forme de l'objet correspond au contrat TypeScript.

Pour plus de détails, consultez [[Le pattern Repository|le-pattern-repository-fr-FR]].

## Bonnes pratiques et cas d'usage

* **Code partagé** : vous pouvez théoriquement partager vos schémas Zod entre le frontend et le backend en les plaçant dans un répertoire partagé (ex : `src/types`), bien que StartER conseille par défaut de garder les validations frontend dédiées à l'expérience utilisateur et les validations backend dédiées à la rigueur de la base de données.
* **Affichage des erreurs** : côté client, `z.treeifyError(parsed.error)` structure facilement les messages d'erreur afin de pouvoir les afficher sous les champs fautifs.

## Voir aussi

* [[API Express et validation|api-express-et-validation-fr-FR]]
* [[Composants et hooks React|composants-et-hooks-react-fr-FR]]
