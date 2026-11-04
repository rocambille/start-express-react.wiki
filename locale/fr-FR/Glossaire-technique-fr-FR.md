**Résumé** : Ce lexique définit les termes techniques, acronymes et concepts couramment employés dans la documentation de StartER.

**Ce que vous apprendrez :**
- Trouver les définitions des termes techniques utilisés dans le wiki
- Comprendre les acronymes comme SSR, HMR, CSRF, JWT et ORM

Dès qu'un terme vous semble obscur au cours d'un tutoriel, n'hésitez pas à venir vérifier sa signification ici.

## Architecture centrale

| Terme | Définition | Introduit dans |
|-------|-----------|----------------|
| **Serveur unique** | Architecture où Express héberge à la fois l'API et sert le frontend React. | [[Un serveur unique|un-serveur-unique-fr-FR]] |
| **SSR** | Server-Side Rendering : le serveur pré-génère le HTML de la page avant envoi. | [[Le cycle requête-réponse|le-cycle-requête-réponse-fr-FR]] |
| **Hydratation** | Phase client où React s'attache au HTML du SSR pour le rendre interactif. | [[Le cycle requête-réponse|le-cycle-requête-réponse-fr-FR]] |
| **Environnement (.env)** | Variables de configuration avec validation stricte au démarrage de l'app. | [[Installation|installation-fr-FR]] |

## React

| Terme | Définition | Introduit dans |
|-------|-----------|----------------|
| **Suspense** | Pattern React moderne permettant aux composants d'indiquer un état d'attente. | [[Composants et hooks React|composants-et-hooks-react-fr-FR]] |
| **use() / getOrFetch()** | Primitives permettant de lire des promesses dans les composants en évitant les doublons d'appels API. | [[Composants et hooks React|composants-et-hooks-react-fr-FR]] |
| **mutate()** | Helper standard pour coordonner une modification (POST/PUT/DELETE) avec protection CSRF et invalidation du cache. | [[Composants et hooks React|composants-et-hooks-react-fr-FR]] |
| **useRefresh()** | Hook réactif granulaire permettant aux composants de se re-suspendre lorsque leur ressource observée est rafraîchie. | [[Composants et hooks React|composants-et-hooks-react-fr-FR]] |

## Express

| Terme | Définition | Introduit dans |
|-------|-----------|----------------|
| **Middleware** | Fonction intermédiaire traitant la requête avant l'action (Parsing). | [[API Express et validation|api-express-et-validation-fr-FR]] |
| **Validator (Zod)** | Middleware utilisant Zod pour nettoyer et typer les données entrantes. | [[API Express et validation|api-express-et-validation-fr-FR]] |
| **Param converter** | Usine injectant automatiquement une entité de la base de données dans `req`. | [[API Express et validation|api-express-et-validation-fr-FR]] |
| **Action** | Fonction terminale traitant une requête et produisant une réponse. | [[API Express et validation|api-express-et-validation-fr-FR]] |

## Données & Persistance

| Terme | Définition | Introduit dans |
|-------|-----------|----------------|
| **Repository** | Couche d'accès aux données centralisant toutes les requêtes SQL (ex: `itemRepository`). | [[Le pattern Repository|le-pattern-repository-fr-FR]] |
| **Soft delete** | Stratégie de suppression non destructrice marquant une entrée avec `deleted_at`. | [[Le pattern Repository|le-pattern-repository-fr-FR]] |

## Sécurité

| Terme | Définition | Introduit dans |
|-------|-----------|----------------|
| **Magic link** | Système d'authentification robuste par lien email, remplaçant le mot de passe. | [[Authentification|authentification-fr-FR]] |
| **Opaque token** | Jeton de connexion aléatoire et unique, haché et stocké en base de données. | [[Authentification|authentification-fr-FR]] |
| **JWT** | JSON Web Token : jeton signé transportant la session dans un cookie sécurisé. | [[Authentification|authentification-fr-FR]] |
| **CSRF / Double-submit** | Protection validant que la requête provient bien de notre interface web. | [[Sécurité|sécurité-fr-FR]] |

## Qualité & Tests

| Terme | Définition | Introduit dans |
|-------|-----------|----------------|
| **Contract-driven testing** | Méthode de test listant de façon déclarative les cas et réponses attendus de l'API. | [[Contrats et vérification|contrats-et-vérification-fr-FR]] |
