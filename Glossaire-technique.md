| Terme | Définition |
|-------|-----------|
| **Action** | Fonction Express qui traite une requête et produit une réponse (équivalent d'un *controller* dans d'autres frameworks). |
| **CSP** | Content-Security-Policy — en-tête HTTP qui restreint les sources autorisées pour les scripts, styles et autres ressources. |
| **CSRF** | Cross-Site Request Forgery — attaque où un site malveillant exploite la session d'un utilisateur authentifié. |
| **Double-submit** | Pattern de protection CSRF où le client envoie le même jeton dans un cookie et un en-tête HTTP. |
| **Hydratation** | Phase côté client où React reprend le contrôle d'une page rendue par le serveur (SSR), en attachant les événements. |
| **JWT** | JSON Web Token — jeton signé qui atteste l'identité d'un utilisateur sans état côté serveur. |
| **Middleware** | Fonction intermédiaire dans Express qui traite la requête avant qu'elle n'atteigne l'action finale (ex. : validation, authentification). |
| **Module** | Unité fonctionnelle isolée dans `src/express/modules/` regroupant routes, actions, repository et validateur pour une entité donnée. |
| **Repository** | Classe d'accès aux données qui encapsule les requêtes SQL pour une entité (ex. : `itemRepository`). |
| **Soft delete** | Stratégie de suppression douce : l'enregistrement est marqué avec un `deleted_at` au lieu d'être physiquement supprimé. |
| **SSR** | Server-Side Rendering — le serveur génère le HTML de la page avant de l'envoyer au navigateur. |
| **Stateless** | Architecture sans état côté serveur : chaque requête contient toutes les informations nécessaires à son traitement. |
