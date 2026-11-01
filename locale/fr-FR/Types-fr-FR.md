**Résumé** : La cohérence du typage est essentielle pour assurer la robustesse et la fiabilité du code. StartER s'appuie sur TypeScript pour garantir cette cohérence de bout en bout : du client (React) au serveur (Express). Cette page présente deux techniques fondamentales de typage utilisées dans le framework.

**Ce que vous apprendrez :**
- Déclarer des types partagés dans le répertoire global `types/`
- Inférer les types partagés à partir des schémas Zod
- Utiliser `declare global` pour étendre les types de requête Express

## Le rôle de TypeScript

StartER utilise TypeScript pour garantir un contrat strict et partagé entre votre base de données, votre API, et vos composants.

## Implémentation dans StartER

### Types partagés ambiants : `src/types/index.d.ts`

Le fichier ambiant `src/types/index.d.ts` réexporte les types de ressources directement depuis leurs fichiers de schéma Zod sous forme de source unique de vérité (`*Schemas.ts`). Cela rend les types d'entités accessibles globalement dans le backend et le frontend sans besoin d'importation explicite ni de dépendance directe à `zod` dans les déclarations ambiantes.

```typescript
// src/types/index.d.ts
type Item = import("../express/modules/item/itemSchemas").Item;
type User = import("../express/modules/user/userSchemas").User;
```

Dans `src/express/modules/item/itemSchemas.ts`, le type est inféré directement à partir du schéma Zod maître :

```typescript
export const ItemSchema = z.object({
  id: z.number(),
  title: z.string().max(255),
  user_id: z.number(),
});

export type Item = z.infer<typeof ItemSchema>;
```

Les types définis dans `src/types/index.d.ts` sont automatiquement disponibles dans l'ensemble de l'application.

Dans les composants React, ces types sont utilisés directement. Par exemple, dans une version simplifiée de `src/react/components/item/ItemList.tsx` :

```typescript
const items = use(getOrFetch<Item[]>("/api/items"));
```

Ici, `Item[]` indique que la variable `items` contient un tableau d'objets conformes au type `Item`.

> [!TIP]
> La signature simple `getOrFetch<Item[]>("/api/items")` est utilisée ici à titre d'illustration de l'inférence de type. Pour les ressources paginées, voir [[Pagination|pagination-fr-FR]] pour la signature de `getOrFetch` avec options.

De même, dans les modules Express, les repositories importent directement les schémas maîtres pour valider les lignes SQL en toute sécurité. Par exemple, dans `src/express/modules/item/itemRepository.ts` :

```typescript
import { ItemSchema } from "./itemSchemas";

// ...

findAll(limit: number, offset: number): Item[] {
  // ...

  return rows.map((row) => ItemSchema.parse(row));
}
```

Le même type `Item` est partagé entre Express et React. Le parsing des lignes SQL via `ItemSchema.parse(row)` garantit la sécurité de typage à l'exécution.

### Fusion de déclaration pour l'interface Request d'Express

Les interfaces dans TypeScript sont *ouvertes*. Si une interface est définie avec le nom d'une interface existante, ses propriétés s'ajoutent à l'original. Cette capacité, appelée *declaration merging*, permet d'ajouter des propriétés à une interface existante sans la redéfinir entièrement. StartER exploite cette technique pour enrichir l'interface `Request` d'Express avec des données spécifiques à chaque module.

Chaque module Express qui ajoute une propriété à l'objet `Request` le fait via un bloc `declare global`. Par exemple, dans `src/express/modules/item/itemParamConverter.ts` :

```typescript
declare global {
  namespace Express {
    interface Request {
      item: Item;
    }
  }
}
```

Après cette déclaration, TypeScript reconnaît `req.item` comme une propriété valide de type `Item` sur tous les objets `Request` d'Express dans l'application.

```typescript
req.item = item;  // OK: req.item exists
```

Ainsi, chaque module étend `Request` avec ce dont il a besoin, avec un effet de cascade sur le reste du projet. L'IDE et le compilateur TypeScript reconnaissent les propriétés ajoutées comme légitimes.

## Bonnes pratiques et cas d'usage

1. **Gardez les types communs dans `index.d.ts`** : ce sont ceux partagés entre Express et React. Cela évite la duplication et garantit que le frontend et le backend partagent le même contrat de données.
2. **Une déclaration = une responsabilité** : chaque module doit étendre `Request` uniquement pour ses besoins. Si un module étend `Request` avec des propriétés qui ne le concernent pas, les types deviennent imprévisibles pour les autres modules.
3. **Nommez les propriétés de manière cohérente** (par exemple `req.item`, `req.user`...) : des conventions de nommage facilitent la lecture du code et réduisent les erreurs de saisie (autocomplétion fiable).
4. **Évitez les collisions de noms entre modules** : deux modules utilisant le même nom de propriété sur `Request` produiraient un conflit de types silencieux.
5. **Documentez pourquoi une propriété est ajoutée** : le `declare global` est invisible dans le fichier qui l'utilise, donc un commentaire expliquant le besoin aide le futur contributeur (souvent vous-même).
6. **Typez strictement les schémas de formulaires avec les types ambiants** : annotez les schémas Zod des composants avec `z.ZodType<Pick<Entity, "field">>` pour vous assurer que les formulaires frontend détectent les modifications de propriétés d'entités à la compilation sans importer de code d'exécution backend.

## Voir aussi

* [[API Express et validation|api-express-et-validation-fr-FR]]
