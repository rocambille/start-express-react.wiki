**Résumé** : Apprenez à implémenter la pagination côté client et côté serveur en utilisant les en-têtes HTTP standards (`Range` et `Content-Range`), en conservant des réponses API épurées et une interface React pilotée par l'URL.

**Ce que vous apprendrez :**
- Pourquoi le renvoi de collections complètes dans une seule réponse crée des goulots d'étranglement
- Comment les compromis de pagination diffèrent entre les enveloppes JSON et les en-têtes HTTP Range
- Comment implémenter la sémantique HTTP Range dans Express avec les codes de statut `206 Partial Content` et `416`
- Comment configurer la couche de cache React pour gérer des en-têtes personnalisés et l'analyse de réponse
- Comment construire un composant `Pagination` piloté par l'URL s'intégrant parfaitement à la navigation du navigateur

## Le défi des collections grandissantes

Au démarrage d'une application, renvoyer tous les éléments depuis `GET /api/items` fonctionne très bien. Cependant, lorsque la base de données passe de quelques dizaines à des milliers d'enregistrements, deux problèmes apparaissent :

1. La requête, la sérialisation et le transfert de milliers de lignes ralentissent les temps de réponse réseau et surchargent le DOM du navigateur.
2. Les utilisateurs ont besoin d'un moyen structuré pour naviguer dans de grands ensembles de données via des pages ou un défilement infini.

Pour résoudre cela, l'application doit récupérer les données par **tranches** tout en informant le client du nombre total d'éléments existants.

## Comparaison des stratégies de pagination

Il existe deux manières principales de concevoir une API HTTP paginée.

### Stratégie 1 : Envelopper le corps de la réponse

De nombreuses API enveloppent le tableau renvoyé dans un objet JSON :

```json
{
  "items": [
    { "id": 1, "title": "Premier item" }
  ],
  "total": 42
}
```

Bien que simple à comprendre, cette approche modifie la structure racine de la réponse, passant d'un tableau (`Item[]`) à un objet. Les clients d'API existants qui s'attendent à un tableau sont cassés, et les métadonnées de pagination sont incluses dans la réponse même lorsque les clients n'en ont pas besoin. De plus, le serveur fixe souvent la taille des pages de manière rigide.

### Stratégie 2 : Les en-têtes HTTP Range (RFC 9110)

HTTP gère nativement les transferts partiels de ressources via des en-têtes standards. Le même mécanisme utilisé par les lecteurs vidéo pour demander des plages d'octets peut être appliqué aux collections d'items en utilisant une unité personnalisée `items` :

```http
GET /api/items
Range: items=0-9

HTTP/1.1 206 Partial Content
Accept-Ranges: items
Content-Range: items 0-9/42

[...10 items...]
```

Cette approche offre plusieurs avantages :
- Le corps de réponse JSON reste un tableau épuré `Item[]`.
- Le nombre total d'items voyage dans l'en-tête `Content-Range`.
- Le serveur reste agnostique vis-à-vis des pages (il traite des décalages d'items début/fin, pas des numéros de page).
- Les clients peuvent demander la taille de tranche qui convient le mieux à leur mise en page.

## Responsabilités du client et du serveur

Une décision d'architecture clé dans StartER est la séparation des responsabilités :

- **Le serveur** reçoit les requêtes de plages d'items (`items=0-9`) et renvoie la tranche demandée ainsi que les en-têtes de comptage total. Il ne connaît ni ne se soucie des numéros de page ou de la taille des pages côté interface.
- **Le client** lit le numéro de page dans l'URL (`?page=2`), convertit le numéro de page en plages d'items selon une constante locale `PAGE_SIZE`, et effectue l'appel fetch.

```
URL : /items?page=2
  ↓ (page 2 avec PAGE_SIZE 10 → items=10-19)
Requête : GET /api/items avec Range: items=10-19
  ↓
Réponse : 206 Partial Content avec Content-Range: items 10-19/42
```

Puisque l'état de la page vit dans la chaîne de requête d'URL (`?page=2`), les boutons précédent/suivant du navigateur, les marque-pages et le rendu côté serveur (SSR) fonctionnent immédiatement.

## Implémentation serveur dans Express

### 1. Comptage total dans le repository

Pour commencer, nous avons ajouté une méthode `count()` dans `itemRepository.ts` pour récupérer le nombre total d'enregistrements non supprimés :

```typescript
// src/express/modules/item/itemRepository.ts

count(): number {
  const row = database
    .prepare("select count(*) as total from item where deleted_at is null")
    .get();

  return Number(row?.total);
}
```

### 2. Gestionnaire de requête par plage

Dans `itemActions.ts`, le gestionnaire `browse` analyse l'en-tête `Range`, valide les limites demandées et renvoie une réponse `206 Partial Content` :

```typescript
// src/express/modules/item/itemActions.ts

const browse: RequestHandler = (req, res) => {
  res.setHeader("Accept-Ranges", "items");

  // Analyse de l'en-tête Range
  const match = req.headers.range?.match(/^items=(\d+)-(\d+)$/);

  if (!match) {
    res.sendStatus(400);
    return;
  }

  // Calcul des limites
  const [start, end] = [Number(match[1]), Number(match[2])];

  // Vérification des limites
  const total = itemRepository.count();

  // Une collection vide est envoyée en entier : une liste vide n'est pas une erreur
  if (total === 0) {
    res.setHeader("Content-Range", "items */0");
    res.status(200).json([]);
    return;
  }

  if (start < 0 || start > end || start >= total) {
    res.setHeader("Content-Range", `items */${total}`);
    res.sendStatus(416);
    return;
  }

  // Récupération des items
  const limit = end - start + 1;
  const items = itemRepository.findAll(limit, start);

  // Envoi de la réponse
  res.setHeader(
    "Content-Range",
    `items ${start}-${Math.min(end, total - 1)}/${total}`,
  );
  res.status(206).json(items);
};
```

Résumé des codes de statut :
| Code de statut | Situation | En-tête envoyé |
|---|---|---|
| `200 OK` | Collection vide (`total = 0`), envoyée en entier sous forme de `[]` | `Content-Range: items */0` |
| `206 Partial Content` | Plage valide demandée | `Content-Range: items début-fin/total` |
| `400 Bad Request` | Format d'en-tête `Range` manquant ou invalide | - |
| `416 Range Not Satisfiable` | Plage hors limites (`start >= total`) | `Content-Range: items */total` |

> [!IMPORTANT]
> L'en-tête `Accept-Ranges: items` est envoyé dans tous les cas pour indiquer que le serveur accepte les requêtes de plages d'items.

## Implémentation frontend dans React

### 1. Extension du helper de cache

Comme les requêtes mises en cache dans le `use()` de React reposent sur l'identité des promesses, la récupération de différentes plages d'items nécessite des entrées de cache distinctes. Le helper `getOrFetch` accepte un paramètre `options` permettant des en-têtes personnalisés et une analyse personnalisée des réponses :

```typescript
// src/react/helpers/cache.ts

export const getOrFetch = <T>(
  url: string,
  options?: {
    parse?: (response: Response) => Promise<T>;
    headers?: Record<string, string>;
    ttl?: number;
  },
): Promise<T>
```

Lorsque `options.headers` est fourni, la clé de cache combine l'URL et les en-têtes sérialisés (`url\0headers`). Un helper utilitaire extrait le nombre total depuis `Content-Range` :

```typescript
// src/react/helpers/pagination.ts

export const parseContentRangeTotal = (header: string | null): number => {
  const match = /\/(\d+)$/.exec(header ?? "");
  return match ? Number(match[1]) : 0;
};
```

`getOrFetch` est importée depuis `cache.ts` et `parseContentRangeTotal` est importée depuis `pagination.ts`. Les deux fonctions sont utilisées dans le composant `ItemList` (voir ci-dessous).

### 2. Affichage des items paginés

Le composant `ItemList` calcule les plages d'items à partir du paramètre d'URL `?page=N`, transmet l'en-tête `Range` à `getOrFetch`, et extrait à la fois les données d'items et le nombre total :

```tsx
// src/react/components/item/ItemList.tsx
import { use } from "react";
import { Link, useSearchParams } from "react-router";
import { getOrFetch, useRefresh } from "../../helpers/cache";
import { parseContentRangeTotal } from "../../helpers/pagination";
import { useMe } from "../auth/MeContext";
import Pagination from "../Pagination";

const PAGE_SIZE = 10;

function ItemList() {
  useRefresh("/api/items");

  const { isAuthenticated } = useMe();

  const [searchParams] = useSearchParams();
  const page = Number(searchParams.get("page")) || 1;
  const start = (page - 1) * PAGE_SIZE;
  const end = start + PAGE_SIZE - 1;

  const { items, total } = use(
    getOrFetch<{ items: Item[]; total: number }>("/api/items", {
      headers: { Range: `items=${start}-${end}` },
      parse: async (res) => ({
        items: await res.json(),
        total: parseContentRangeTotal(res.headers.get("Content-Range")),
      }),
    }),
  );

  return (
    <>
      <h1>Items</h1>
      {isAuthenticated && (
        <Link to="/items/new" data-testid="items-new">
          Add
        </Link>
      )}

      <ul>
        {items.map((item) => (
          <li key={item.id}>
            <Link to={`/items/${item.id}`}>{item.title}</Link>
          </li>
        ))}
      </ul>
      <Pagination total={total} pageSize={PAGE_SIZE} currentPage={page} />
    </>
  );
}

export default ItemList;
```

### 3. Le composant `Pagination`

Le composant `Pagination` affiche des liens de navigation accessibles basés sur le nombre total d'items et la page courante :

```tsx
// src/react/components/Pagination.tsx

import { Link, useSearchParams } from "react-router";

interface PaginationProps {
  total: number;
  pageSize: number;
  currentPage: number;
}

function Pagination({ total, pageSize, currentPage }: PaginationProps) {
  const [searchParams] = useSearchParams();

  const totalPages = Math.ceil(total / pageSize);

  if (totalPages <= 1) return null;

  // "?q=stuff&page=3" : change la page, garde le reste
  const toPage = (page: number) => {
    const next = new URLSearchParams(searchParams);
    next.set("page", String(page));

    return `?${next.toString()}`;
  };

  return (
    <nav aria-label="Pagination">
      {currentPage > 1 && <Link to={toPage(currentPage - 1)}>Previous</Link>}

      {Array.from({ length: totalPages }, (_, i) => i + 1).map((page) => (
        <Link
          key={page}
          to={toPage(page)}
          aria-current={page === currentPage ? "page" : undefined}
        >
          {page}
        </Link>
      ))}

      {currentPage < totalPages && (
        <Link to={toPage(currentPage + 1)}>Next</Link>
      )}
    </nav>
  );
}

export default Pagination;
```

Le parent calcule `currentPage` depuis l'URL et le passe en prop. `Pagination` ne lit les paramètres de recherche que pour conserver les autres (recherche, filtres, tri) lors d'un changement de page.

## Aide-mémoire : Ajouter la pagination à une nouvelle ressource

Voici la liste des étapes pour ajouter la pagination à n'importe quelle ressource dans StartER (disons `products` pour l'exemple) :

1. **Repository** (`src/express/modules/product/productRepository.ts`) :
   Ajoutez une méthode `count(): number` exécutant `select count(*) as total from product where deleted_at is null`.

2. **Actions** (`src/express/modules/product/productActions.ts`) :
   Dans l'action `browse` :
   - Définissez l'en-tête `res.setHeader("Accept-Ranges", "products")`.
   - Analysez `req.headers.range` avec `/^products=(\d+)-(\d+)$/`. Renvoyez `400` si manquant ou invalide.
   - Récupérez `total = productRepository.count()`. S'il vaut `0`, renvoyez `200 OK` avec `[]` et `Content-Range: products */0`.
   - Renvoyez `416` avec `Content-Range: products */total` si `start < 0`, `start > end`, ou `start >= total`.
   - Récupérez la tranche `productRepository.findAll(end - start + 1, start)`.
   - Renvoyez `206 Partial Content` avec l'en-tête `Content-Range: products début-min(fin, total - 1)/total`.

3. **Composant React** (`src/react/components/product/ProductList.tsx`) :
   - Lisez la page depuis l'URL : `const page = Number(searchParams.get("page")) || 1;`
   - Calculez les limites : `start = (page - 1) * PAGE_SIZE`, `end = start + PAGE_SIZE - 1`.
   - Appelez `getOrFetch` avec l'en-tête `Range` et l'option `parse` :
     ```tsx
     const { products, total } = use(
       getOrFetch<{ products: Product[]; total: number }>("/api/products", {
         headers: { Range: `products=${start}-${end}` },
         parse: async (res) => ({
           products: await res.json(),
           total: parseContentRangeTotal(res.headers.get("Content-Range")),
         }),
       }),
     );
     ```
   - Affichez `<Pagination total={total} pageSize={PAGE_SIZE} currentPage={page} />`.

4. **Contrat d'API** (`tests/contracts/products.ts`) :
   - Définissez `request: { headers: { Range: "products=0-9" } }`.
   - Attendez `response: { status: 206, headers: { "content-range": "products 0-9/total" } }`.

## Endpoints non paginés : l'échappatoire simple

Toutes les ressources de votre application ne nécessitent pas de pagination. Pour les petites collections finies (telles que des tags, catégories, rôles ou options de menus déroulants), vous pouvez tout à fait vous passer des en-têtes `Range` et utiliser des réponses JSON standards avec un statut `200 OK`.

### 1. Backend : renvoyer un tableau direct

```typescript
// src/express/modules/tag/tagActions.ts

const browse: RequestHandler = (_req, res) => {
  const tags = tagRepository.findAll();

  res.json(tags); // 200 OK avec le tableau Tag[]
};
```

### 2. Frontend : un `getOrFetch` en une seule ligne

Sans en-têtes `Range`, la récupération de données dans React se résume à une seule ligne déclarative :

```tsx
// src/react/components/tag/TagList.tsx

function TagList() {
  const tags = use(getOrFetch<Tag[]>("/api/tags"));

  return (
    <ul>
      {tags.map((tag) => (
        <li key={tag.id}>{tag.name}</li>
      ))}
    </ul>
  );
}
```

### Optionnel : Support de pagination hybride

Si vous souhaitez qu'un endpoint renvoie l'ensemble de la collection par défaut tout en permettant le découpage par tranches lorsque le client le demande :

```typescript
const browse: RequestHandler = (req, res) => {
  res.setHeader("Accept-Ranges", "items");

  // Repli : si aucun en-tête Range n'est envoyé, renvoyer la liste complète (200 OK)
  if (!req.headers.range) {
    const items = itemRepository.findAll(itemRepository.count(), 0);
    res.json(items);
    return;
  }

  // Sinon, valider l'en-tête Range et renvoyer un statut 206 Partial Content
  const match = req.headers.range.match(/^items=(\d+)-(\d+)$/);
  if (!match) {
    res.sendStatus(400);
    return;
  }

  // [Logique de découpage par Range...]
};
```

## Concepts de pagination avancés

- **En-têtes de réponse Link (RFC 8288)** : des API telles que GitHub utilisent les en-têtes `Link` pour fournir directement les URL `rel="next"` et `rel="prev"`. Lors de l'utilisation de plages d'items gérées par le client, les calculs de décalage s'effectuent directement côté client.
- **Pagination par curseur** : pour les ensembles de données très volumineux ou évoluant rapidement, la pagination par décalage (`OFFSET N`) peut devenir lente et sauter ou dupliquer des enregistrements lors d'insertions simultanées. La pagination par curseur utilise un jeton opaque (tel qu'un ID d'item ou un horodatage) pour récupérer les enregistrements après un point spécifique.

## Voir aussi

* [[Créer sa première ressource|créer-sa-première-ressource-fr-FR]]
* [[API Express et validation|api-express-et-validation-fr-FR]]
* [[Composants et hooks React|composants-et-hooks-react-fr-FR]]
* [[Contrats et vérification|contrats-et-vérification-fr-FR]]
