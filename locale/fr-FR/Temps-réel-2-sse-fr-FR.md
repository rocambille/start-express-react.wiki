**Résumé** : Les Server-Sent Events (SSE) maintiennent une seule connexion HTTP ouverte pour toute la durée de la session. Le serveur envoie des événements sur cette connexion à la demande, sans avoir à se reconnecter à chaque fois. SSE est le bon choix quand les données ne circulent que du serveur vers le client.

**Ce que vous apprendrez :**
- Comment fonctionne une réponse persistante `text/event-stream`
- Comment implémenter un endpoint SSE dans Express
- Comment consommer les événements avec l'API `EventSource` du navigateur
- Pourquoi le comportement CSRF est différent avec SSE
- Quelle limitation motive la technique suivante (WebSockets)

---

*Partie 2 d'une série en trois parties. Précédent : [[Temps réel 1 : long polling|temps-réel-1-long-polling-fr-FR]] · Suite : [[Temps réel 3 : WebSockets|temps-réel-3-websockets-fr-FR]]*

---

## Le problème laissé par le long polling

Le long polling envoie une nouvelle requête HTTP pour chaque événement. À 10 événements par seconde, cela représente 10 connexions TCP par seconde, 10 poignées de mains TLS, 10 jeux d'en-têtes de requête. Sous charge soutenue, le coût s'accumule.

SSE résout ce problème en inversant le modèle : le client ouvre une seule connexion et la maintient ouverte. Le serveur écrit sur cette connexion chaque fois qu'il a des données.

## Fonctionnement de SSE

Une réponse SSE est une réponse HTTP ordinaire avec :

- `Content-Type: text/event-stream`
- La connexion maintenue ouverte
- Les données écrites au format `data: <contenu>\n\n`

> [!IMPORTANT]
> Les doubles retours à la ligne `\n\n` sont critiques : le premier `\n` termine la ligne `data: <payload>`, et le second `\n` marque la fin de l'événement (avec une ligne vide avant le prochain événement). Si vous omettez le second `\n`, le navigateur ne séparera pas les événements et les traitera comme un seul message.

L'objet `EventSource` intégré au navigateur gère automatiquement la reconnexion si la connexion est interrompue.

```
Client                        Serveur
  |--- GET /stream ----------->|
  |<-- 200 (en-têtes seulement)|
  |<-- data: {...} ------------|  (envoyé dès disponible)
  |<-- data: {...} ------------|
  |<-- data: {...} ------------|
  |                            |  (connexion maintenue ouverte)
```

## Implémentation dans Express

En réutilisant le `notificationEmitter` de la partie 1 :

```typescript
import type { RequestHandler } from "express";
import { notificationEmitter } from "../../helpers/notificationEmitter";

const streamNotifications: RequestHandler = (req, res) => {
  res.setHeader("Content-Type", "text/event-stream");
  res.setHeader("Cache-Control", "no-cache");
  res.setHeader("Connection", "keep-alive");
  res.flushHeaders(); // envoie les en-têtes immédiatement ; laisse le corps ouvert

  const send = (count: number) =>
    res.write(`data: ${JSON.stringify({ count })}\n\n`);

  notificationEmitter.on("update", send);

  req.on("close", () => {
    notificationEmitter.off("update", send);
  });
};
```

Déclaration de la route :

```typescript
router.get("/api/notifications/stream", authActions.verifyAccessToken, notificationActions.streamNotifications);
```

> [!NOTE]
> Si le serveur est derrière un proxy Nginx, ajoutez l'en-tête `X-Accel-Buffering: no`. Nginx met les réponses en mémoire tampon par défaut ; cela casse SSE car les données n'atteignent jamais le navigateur avant que le tampon soit plein.

## Implémentation côté client

L'API `EventSource` du navigateur gère la connexion, l'analyse des données et la reconnexion automatique :

```typescript
const source = new EventSource("/api/notifications/stream");

source.onmessage = (event) => {
  const { count } = JSON.parse(event.data);
  onUpdate(count);
};

source.onerror = () => {
  // EventSource se reconnecte automatiquement après une erreur
  // onerror se déclenche à chaque tentative échouée : aucune logique manuelle nécessaire
};
```

Dans un composant React :

```tsx
const [count, setCount] = useState(0);

useEffect(() => {
  const source = new EventSource("/api/notifications/stream");

  source.onmessage = (event) => {
    const { count } = JSON.parse(event.data);
    setCount(count);
  };

  return () => source.close();
}, []);
```

## CSRF

`EventSource` ne prend pas en charge les en-têtes de requête personnalisés. Le schéma standard avec l'en-tête `X-CSRF-Token` utilisé par `apiMutate()` ne s'applique pas ici.

C'est acceptable parce qu'`EventSource` n'émet que des requêtes `GET`, et que le middleware CSRF ignore les méthodes sûres. Les endpoints SSE devraient être par nature en lecture seule et ne devraient jamais muter l'état du serveur. Ils ne devraient donc pas nécessiter de protection CSRF.

L'authentification s'applique toujours. La route `GET /api/notifications/stream` exécute `verifyAccessToken`, qui lit le JWT depuis le cookie. Les cookies sont envoyés automatiquement par le navigateur sur chaque requête, y compris les connexions `EventSource`.

## Événements nommés

SSE prend en charge des types d'événements nommés. Le serveur écrit `event: <nom>\n` avant `data:`, et le client écoute avec `source.addEventListener` :

```typescript
// Serveur
res.write(`event: mention\ndata: ${JSON.stringify({ from: "alice" })}\n\n`);
res.write(`event: like\ndata: ${JSON.stringify({ post: 42 })}\n\n`);
```

> [!IMPORTANT]
> Notez que `event:` doit précéder `data:` sur une ligne séparée, et qu'il doit y avoir une ligne vide entre les événements (d'où l'utilisation de `\n` et `\n\n` pour séparer les lignes et les événements). Sinon, le navigateur ne pourra pas séparer les événements et les traitera comme un seul et même message.

```typescript
// Client
source.addEventListener("mention", (event) => { ... });
source.addEventListener("like", (event) => { ... });
```

Cela permet de multiplexer plusieurs types de notifications sur une seule connexion.

## Limitations

- **Serveur vers client seulement** : le client ne peut pas envoyer de données au serveur via la connexion SSE. Toute action initiée par le client nécessite un appel `fetch` séparé.
- **Le sens unique est souvent suffisant** : hormis le chat en direct, la plupart des fonctionnalités temps réel (notifications, compteurs en direct, flux d'activité) ne vont que dans un sens. SSE est fréquemment la bonne réponse finale plutôt qu'une étape intermédiaire.
- **Même limite de montée en charge que le long polling** : le `notificationEmitter` est en mémoire, dans le processus courant. Plusieurs instances de serveur nécessitent un courtier de messages.

Si le client doit envoyer des données à haute fréquence via la même connexion, et qu'un `fetch` séparé par message est trop coûteux, c'est là que les WebSockets deviennent pertinents.

## Voir aussi

* [[Temps réel 1 : long polling|temps-réel-1-long-polling-fr-FR]] : la technique de base que celle-ci remplace
* [[Temps réel 3 : WebSockets|temps-réel-3-websockets-fr-FR]] : communication bidirectionnelle
* [[API Express et validation|api-express-et-validation-fr-FR]]
* [[Authentification|authentification-fr-FR]]
