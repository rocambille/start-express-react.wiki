**Résumé** : Zod est une bibliothèque de validation de schéma et de déclaration de type. StartER l'utilise pour garantir l'intégrité des données à la fois dans le backend (API) et le frontend (Formulaires).

**Ce que vous apprendrez :**
- Définir des schémas Zod centralisés comme source unique de vérité (`*Schemas.ts`)
- Utiliser les schémas Zod pour la validation d'entrée Express et le parsing de sortie SQLite
- Implémenter la validation de formulaire côté client dans les composants React avec `z.ZodType`

## Validation côté Express & Source unique de vérité (`*Schemas.ts`)

Côté backend, les schémas Zod sont centralisés par ressource dans `*Schemas.ts` comme source unique de vérité.

Dans votre fichier de schéma (par exemple `itemSchemas.ts`), définissez le schéma maître de l'entité (`ItemSchema`) et dérivez le schéma DTO d'entrée (`ItemDTOSchema`) via `.omit()` :

```typescript
// src/express/modules/item/itemSchemas.ts
import { z } from "zod";

export const ItemSchema = z.object({
  id: z.number(),
  title: z.string().max(255, "Le titre ne doit pas dépasser 255 caractères"),
  user_id: z.number(),
});

export type Item = z.infer<typeof ItemSchema>;

export const ItemDTOSchema = ItemSchema.omit({
  id: true,
  user_id: true,
});

export type ItemDTO = z.infer<typeof ItemDTOSchema>;
```

Puis, dans votre fichier de validateurs de module (par exemple `itemValidators.ts`), créez les middlewares de validation Express à l'aide de `createValidator` :

```typescript
// src/express/modules/item/itemValidators.ts
import { createValidator } from "../../helpers/validation";
import { ItemDTOSchema } from "./itemSchemas";

const add = createValidator(
  { body: ItemDTOSchema },
  { inject: (req) => ({ user_id: req.me.id }) }
);

const edit = createValidator(
  { body: ItemDTOSchema },
  { inject: (req) => ({ id: req.item.id, user_id: req.me.id }) }
);

export default { add, edit };
```

Insérez ces handlers middlewares dans vos déclarations de routes API (dans `itemRoutes.ts`) :

```typescript
import itemValidators from "./itemValidators";
import itemActions from "./itemActions";

// Le middleware de validation s'exécute AVANT l'action
router.post("/api/items", itemValidators.add, itemActions.add);
router.put("/api/items/:itemId", itemValidators.edit, itemActions.edit);
```

## Parsing de sortie dans les Repositories

Dans les repositories, Zod est utilisé pour le **Parsing de sortie** via le schéma maître de l'entité (`ItemSchema`).

En analysant les lignes brutes provenant de SQLite avec `ItemSchema.parse(row)`, nous validons en toute sécurité les types issus de SQL sans utiliser d'assertions `as Type`.

> [!IMPORTANT]
> Les schémas maîtres des entités (`ItemSchema` dans `*Schemas.ts`) définissent l'ensemble des types de propriétés et règles de validation. Les schémas DTO d'entrée (`ItemDTOSchema`) en héritent via `.omit()`, garantissant une source unique de vérité à la fois pour le parsing en base de données et la validation des requêtes HTTP.

Pour plus de détails, consultez [[Le pattern Repository|le-pattern-repository-fr-FR]].

## Validation côté React

Dans StartER, les formulaires récupèrent les données avec l'objet natif `FormData`. Avant d'envoyer ces données ou d'appeler l'action, utilisez Zod pour vous assurer que les données sont valides.

Dans vos composants (par exemple `ItemForm.tsx`), définissez votre schéma :

```tsx
import { z } from "zod";

const ItemFormSchema = z.object({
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
    // 1. Validation avec Zod
    const parsed = ItemFormSchema.safeParse(Object.fromEntries(formData));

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

### Typage strict des schémas de formulaires avec les types d'entités partagés (`z.ZodType`)

Pour garantir qu'un schéma de formulaire de composant reste aligné avec le type d'entité partagé (`Item`), vous pouvez annoter le schéma Zod avec `z.ZodType` en utilisant `Pick` ou `Omit` :

```tsx
type ItemFormValues = Pick<Item, "title">;

const ItemFormSchema: z.ZodType<ItemFormValues> = z.object({
  title: z.string().min(1, "Le titre est requis"),
});
```

Si le type `Item` est modifié (par exemple si `title` est renommé ou de nouveaux champs sont ajoutés), TypeScript signalera immédiatement une erreur sur `ItemFormSchema` à la compilation sans coupler React à des imports d'exécution backend.

> [!TIP]
> **Schémas de formulaires client vs. Schémas d'entités**
> Les schémas de formulaires client et les schémas d'entités backend répondent à des besoins distincts et ne peuvent pas toujours être identiques :
> - **Édition directe de propriétés** : Les formulaires simples (comme `ItemForm` modifiant `title: string`) correspondent directement aux propriétés de l'entité et peuvent utiliser `z.ZodType<Pick<Item, ...>>`.
> - **Entrées transformées / Fichiers** : Les formulaires complexes (comme `AvatarUploadForm`) valident un objet `File` du DOM du navigateur (`avatar: z.file()`), alors que l'entité `User` stocke l'URL résultante sous forme de chaîne (`avatar_url: string`).
> 
> Les schémas de formulaire valident les interactions utilisateur avant la transmission HTTP, tandis que les schémas d'entité valident les frontières de la base de données.

## Bonnes pratiques et cas d'usage

* **Code partagé** : vous pouvez théoriquement partager vos schémas Zod entre le frontend et le backend en les plaçant dans un répertoire partagé (ex : `src/types`), bien que StartER conseille par défaut de garder les validations frontend dédiées à l'expérience utilisateur et les validations backend dédiées à la rigueur de la base de données.
* **Affichage des erreurs** : côté client, `z.treeifyError(parsed.error)` structure facilement les messages d'erreur afin de pouvoir les afficher sous les champs fautifs.

## Voir aussi

* [[API Express et validation|api-express-et-validation-fr-FR]]
* [[Composants et hooks React|composants-et-hooks-react-fr-FR]]
* [[Types|types-fr-FR]]
