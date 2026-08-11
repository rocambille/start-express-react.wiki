**Résumé** : Les WebSockets convertissent une connexion HTTP en canal persistant et bidirectionnel. Le navigateur et le serveur peuvent envoyer des messages à tout moment. C'est le bon choix quand le client doit envoyer des données à haute fréquence via une connexion persistante (chat en direct, édition collaborative, jeux multijoueur).

**Ce que vous apprendrez :**
- Comment fonctionne la poignée de main WebSocket et ce que le paquet `ws` apporte
- Comment attacher un serveur WebSocket au `http.Server` existant de StartER
- Comment gérer la différence dev/production causée par le HMR de Vite
- Comment envoyer et recevoir des messages depuis un composant React
- Quand les WebSockets sont nécessaires par rapport à SSE

---

*Partie 3 d'une série en trois parties. Précédent : [[Temps réel 2 : SSE|temps-réel-2-sse-fr-FR]]*

---

## Le problème laissé par SSE

SSE est unidirectionnel : le serveur pousse, le client écoute. Pour un fil de notifications ou un compteur en direct, c'est tout ce dont on a besoin. Pour un chat en direct, le client doit aussi envoyer des messages. SSE nécessite un `fetch` séparé pour chaque message initié par le client, ce qui réintroduit un coût d'ouverture de connexion.

Les WebSockets fournissent une seule connexion sur laquelle les deux parties peuvent écrire à tout moment.

## Fonctionnement des WebSockets

Le navigateur initie une connexion WebSocket avec une requête HTTP `GET` standard portant un en-tête `Upgrade: websocket`. Le serveur accepte la mise à niveau, et à partir de ce moment la connexion n'est plus HTTP : les deux parties échangent des trames de messages sur le même socket TCP.

```
Client                          Serveur
  |--- GET /ws (Upgrade) ------->|
  |<--- 101 Switching Protocols  |
  |<--- message ws --------------|  (le serveur peut pousser)
  |---- message ws ------------->|  (le client peut pousser)
  |<--- message ws --------------|
```

## Installation de `ws`

`ws` est déjà une dépendance indirecte (Vite l'utilise pour son HMR). Installez-le explicitement pour votre propre code :

```bash
npm install ws
npm install --save-dev @types/ws
```

## Attacher le serveur WebSocket à StartER

StartER crée une seule instance `http.Server`. En développement, le HMR de Vite écoute également sur ce même serveur les événements de mise à niveau WebSocket. Pour les partager sans conflit, utilisez `noServer: true` et un gestionnaire `upgrade` manuel qui route par chemin d'URL :

```typescript
// Dans server.ts, dans createServerWith(), après la création de httpServer
import { WebSocketServer } from "ws";

const wss = new WebSocketServer({ noServer: true });

httpServer.on("upgrade", (request, socket, head) => {
  if (request.url === "/ws") {
    wss.handleUpgrade(request, socket, head, (client) => {
      wss.emit("connection", client, request);
    });
    // Le gestionnaire HMR de Vite prend en charge tout le reste automatiquement
  }
});
```

En production, il n'y a pas de serveur Vite, donc tous les événements de mise à niveau correspondant à `/ws` vont vers `wss`.

## Gestion des connexions et diffusion

Un émetteur d'événements partagé permet aux gestionnaires d'action (ou à d'autres codes serveur) de pousser des messages vers tous les clients connectés, sans importer `wss` directement :

```typescript
// src/express/helpers/broadcast.ts
import { EventEmitter } from "node:events";
export const broadcastEmitter = new EventEmitter();
```

```typescript
// Dans server.ts, après la création de wss
import { broadcastEmitter } from "./src/express/helpers/broadcast";
import { WebSocket } from "ws";

wss.on("connection", (ws, request) => {
  // Transmettre les événements de diffusion à ce client
  const onBroadcast = (data: string) => {
    if (ws.readyState === WebSocket.OPEN) {
      ws.send(data);
    }
  };

  broadcastEmitter.on("broadcast", onBroadcast);

  // Transmettre les messages du client à tous les autres clients
  ws.on("message", (data) => {
    broadcastEmitter.emit("broadcast", data.toString());
  });

  ws.on("close", () => {
    broadcastEmitter.off("broadcast", onBroadcast);
  });
});
```

Un gestionnaire d'action Express qui crée un nouveau message peut alors le diffuser :

```typescript
import { broadcastEmitter } from "../../helpers/broadcast";

const createMessage: RequestHandler = (req, res) => {
  const message = messageRepository.create(req.body);
  broadcastEmitter.emit("broadcast", JSON.stringify({ type: "new-message", message }));
  res.status(201).json(message);
};
```

## Authentification

Le navigateur envoie automatiquement les cookies lors de la poignée de main de mise à niveau WebSocket. Le JWT de StartER étant stocké dans un cookie `HttpOnly`, l'authentification fonctionne sans modification : vérifiez le token dans le gestionnaire `connection` de la même façon que `verifyAccessToken` le fait dans les routes Express :

```typescript
import jwt from "jsonwebtoken";
import { serverEnv } from "./src/env/server";

wss.on("connection", (ws, request) => {
  const cookieHeader = request.headers.cookie ?? "";
  const token = cookieHeader
    .split(";")
    .find((c) => c.trim().startsWith("access_token="))
    ?.split("=")[1];

  try {
    const payload = jwt.verify(token ?? "", serverEnv.APP_SECRET);
    // payload.sub est l'identifiant de l'utilisateur authentifié
  } catch {
    ws.close(4401, "Unauthorized");
    return;
  }

  // ...
});
```

## Client React

L'API native `WebSocket` du navigateur ne nécessite aucun import :

```tsx
import { useEffect, useRef, useState } from "react";

function Chat() {
  const [messages, setMessages] = useState([]);
  const ws = useRef<WebSocket | null>(null);

  useEffect(() => {
    ws.current = new WebSocket(`ws://${location.host}/ws`);

    ws.current.onmessage = (event) => {
      const { message } = JSON.parse(event.data);
      setMessages((prev) => [...prev, message]);
    };

    return () => ws.current?.close();
  }, []);

  const send = (text: string) => {
    ws.current?.send(JSON.stringify({ text }));
  };

  // ...
}
```

> [!NOTE]
> Utilisez `wss://` (WebSocket sécurisé) en production quand l'application est servie en HTTPS. `location.host` contient déjà le bon hôte et le bon port, donc `` `ws://${location.host}/ws` `` en développement et `` `wss://${location.host}/ws` `` en production couvre les deux environnements sans coder le port en dur.

## Quand choisir WebSockets plutôt que SSE

| Cas d'usage | Recommandation |
|---|---|
| Cloche de notification, compteur en direct, fil d'activité | **SSE** |
| Chat en direct, jeux multijoueur, édition collaborative | **WebSockets** |
| Messages fréquents du client vers le serveur à faible latence | **WebSockets** |
| Flux serveur vers client uniquement | **SSE** |

SSE est plus simple, fonctionne à travers tous les proxies HTTP standard sans configuration, et intègre la reconnexion automatique. Préférez-le sauf si le client doit réellement envoyer des données à haute fréquence via la même connexion.

## Pour aller plus loin

### Socket.IO

[Socket.IO](https://socket.io/) est une bibliothèque construite au-dessus des WebSockets qui ajoute les salles (diffusion vers des groupes nommés de clients), la reconnexion automatique avec backoff exponentiel, et un repli vers le long polling HTTP pour les environnements où les WebSockets ne sont pas disponibles. Si vous continuiez à développer le schéma `broadcastEmitter` + `wss.clients` ci-dessus, vous finiriez par reconstruire une partie de ce que Socket.IO fournit déjà. Il vaut la peine d'être étudié comme exemple de ce à quoi ressemblent les bibliothèques WebSocket en production.

### WebTransport

[WebTransport](https://developer.mozilla.org/fr/docs/Web/API/WebTransport) est une API basée sur HTTP/3 qui prend en charge à la fois des flux fiables et des datagrammes non fiables sur une seule connexion multiplexée. Elle élimine le blocage de tête de ligne qui affecte les WebSockets (qui fonctionnent sur TCP). Le support des navigateurs est correct mais l'outillage côté serveur Node.js est encore en cours de maturation. Vaut la peine d'être connu comme direction que prend la plateforme, mais pas encore un point de départ pratique pour des fonctionnalités en production.

## Voir aussi

* [[Temps réel 1 : long polling|temps-réel-1-long-polling-fr-FR]]
* [[Temps réel 2 : SSE|temps-réel-2-sse-fr-FR]]
* [[Authentification|authentification-fr-FR]]
* [[Un serveur unique|un-serveur-unique-fr-FR]]
