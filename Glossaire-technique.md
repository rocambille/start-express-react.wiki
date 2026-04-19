**Résumé** : Ce lexique définit les termes techniques, acronymes et concepts couramment employés dans la documentation de StartER.

Dès qu'un terme vous semble obscur au cours d'un tutoriel, n'hésitez pas à venir vérifier sa signification ici.

| Terme | Définition | Introduit dans |
|-------|-----------|----------------|
| **Action** | Fonction Express traitant une requête et produisant une réponse (Contrôleur). | [[API Express et Validation]] |
| **Biome** | Outil tout-en-un ultra-rapide pour le formatage et le linting du code. | [[Installation]] |
| **Cache (React)** | Utilitaire permettant de dédoublonner les appels API au sein d'un même rendu. | [[Composants React et Hooks]] |
| **Contract-Driven Testing** | Méthode de test déclarative basée sur des contrats de réponse attendus. | [[Tests]] |
| **CSRF / Double-submit** | Protection contre les attaques de type falsification de requête via cookie et header. | [[Sécurité]] |
| **Environnement (.env)** | Variables de configuration critiques avec validation stricte au démarrage. | [[Installation]] |
| **JWT** | JSON Web Token : jeton signé transportant la session utilisateur dans un cookie. | [[Authentification]] |
| **Magic Link** | Système d'authentification sécurisé par email sans mot de passe. | [[Authentification]] |
| **Middleware** | Fonction intermédiaire traitant la requête avant l'action (Auth, Validation). | [[API Express et Validation]] |
| **Module** | Dossier auto-contenu regroupant toute la logique d'une ressource (ex: `item`). | [[Structure des répertoires]] |
| **Opaque Token** | Jeton de connexion aléatoire et unique, haché et stocké en base de données. | [[Authentification]] |
| **Param Converter** | Usine injectant automatiquement une entité de la base de données dans `req`. | [[API Express et Validation]] |
| **RefreshContext** | Mécanisme React assurant la mise à jour de l'UI après une mutation de donnée. | [[Composants React et Hooks]] |
| **Repository** | Couche d'accès aux données encapsulant les requêtes SQL (ex: `itemRepository`). | [[Le pattern Repository]] |
| **Soft delete** | Stratégie de suppression marquant un item comme supprimé sans l'effacer (`deleted_at`). | [[Le pattern Repository]] |
| **Stateless** | Architecture sans état côté serveur : chaque requête est autonome via son JWT. | [[Authentification]] |
| **Suspense / use()** | Pattern React moderne permettant aux composants d'attendre leurs données. | [[Composants React et Hooks]] |
| **useMutate** | Hook standard pour effectuer des modifications (POST/PUT/DELETE) et rafraîchir l'UI. | [[Composants React et Hooks]] |
| **Validator** | Middleware utilisant Zod pour valider et typer les données reçues côté client. | [[API Express et Validation]] |
| **Vite** | Serveur de développement et outil de build moderne pour le frontend React. | [[Installation]] |
| **Zod** | Bibliothèque de schéma utilisée pour valider les données sur Express et React. | [[API Express et Validation]] |
