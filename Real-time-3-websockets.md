**Summary**: WebSockets upgrade an HTTP connection into a persistent, bidirectional channel. Both the browser and the server can send messages at any time. This is the right choice when the client must send data at high frequency over a persistent connection (live chat, collaborative editing, multiplayer).

**What you'll learn:**
- How the WebSocket handshake works and what the `ws` package provides
- How to attach a WebSocket server to StartER's existing `http.Server`
- How to handle the dev/production difference caused by Vite's HMR
- How to send and receive messages from a React component
- When WebSockets are necessary vs when SSE is sufficient

---

*Part 3 of a three-part series. Previous: [[Real-time 2: SSE|Real-time-2-sse]]*

---

## The problem left by SSE

SSE is one-directional: the server pushes, the client listens. For a notification feed or a live counter, that is all you need. For a live chat, the client must also send messages. SSE requires a separate `fetch` for each client-initiated message, which reintroduces connection overhead.

WebSockets provide a single connection that both sides can write to at any time.

## How WebSockets work

The browser initiates a WebSocket connection with a standard HTTP `GET` request carrying an `Upgrade: websocket` header. The server accepts the upgrade, and from that point the connection is no longer HTTP: both sides exchange framed messages over the same TCP socket.

```
Client                         Server
  |--- GET /ws (Upgrade) ------>|
  |<--- 101 Switching Protocols |
  |<--- ws message -------------|  (server can push)
  |---- ws message ------------>|  (client can push)
  |<--- ws message -------------|
```

## Installing `ws`

`ws` is already an indirect dependency (Vite uses it for HMR). Install it explicitly for your own code:

```bash
npm install ws
npm install --save-dev @types/ws
```

## Attaching the WebSocket server to StartER

StartER creates a single `http.Server` instance. In development, Vite's HMR also listens on that same server for WebSocket upgrade events. To share it without conflict, use `noServer: true` and a manual `upgrade` handler that dispatches by URL path:

```typescript
// In server.ts, inside createServerWith(), after httpServer is created
import { WebSocketServer } from "ws";

const wss = new WebSocketServer({ noServer: true });

httpServer.on("upgrade", (request, socket, head) => {
  if (request.url === "/ws") {
    wss.handleUpgrade(request, socket, head, (client) => {
      wss.emit("connection", client, request);
    });
    // Vite's HMR handler picks up everything else automatically
  }
});
```

In production there is no Vite server, so all upgrade events that match `/ws` go to `wss` and nothing else listens.

## Handling connections and broadcasting

A shared event emitter lets action handlers (or other server code) push messages to all connected clients without importing `wss` directly:

```typescript
// src/express/helpers/broadcast.ts
import { EventEmitter } from "node:events";
export const broadcastEmitter = new EventEmitter();
```

```typescript
// In server.ts, after wss is created
import { broadcastEmitter } from "./src/express/helpers/broadcast";
import { WebSocket } from "ws";

wss.on("connection", (ws, request) => {
  // Forward broadcast events to this client
  const onBroadcast = (data: string) => {
    if (ws.readyState === WebSocket.OPEN) {
      ws.send(data);
    }
  };

  broadcastEmitter.on("broadcast", onBroadcast);

  // Forward client messages to all other clients
  ws.on("message", (data) => {
    broadcastEmitter.emit("broadcast", data.toString());
  });

  ws.on("close", () => {
    broadcastEmitter.off("broadcast", onBroadcast);
  });
});
```

An Express action that creates a new message can then broadcast it:

```typescript
import { broadcastEmitter } from "../../helpers/broadcast";

const createMessage: RequestHandler = (req, res) => {
  const message = messageRepository.create(req.body);
  broadcastEmitter.emit("broadcast", JSON.stringify({ type: "new-message", message }));
  res.status(201).json(message);
};
```

## Authentication

The browser sends cookies automatically on the WebSocket upgrade handshake. StartER's JWT is stored in a `HttpOnly` cookie, so authentication works without changes: verify the token in the `connection` handler the same way `verifyAccessToken` does in Express routes:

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
    // payload.sub is the authenticated user id
  } catch {
    ws.close(4401, "Unauthorized");
    return;
  }

  // ...
});
```

## React client

The native browser `WebSocket` API requires no import:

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
> Use `wss://` (WebSocket Secure) in production when the app is served over HTTPS. `location.host` already contains the correct host and port, so `ws://${location.host}/ws` in development and `wss://${location.host}/ws` in production covers both environments without hardcoding a port.

## When to choose WebSockets over SSE

| Use case | Recommendation |
|---|---|
| Notification bell, live counter, activity feed | **SSE** |
| Live chat, multiplayer, collaborative editing | **WebSockets** |
| Frequent client-to-server messages at low latency | **WebSockets** |
| Server-to-client push only | **SSE** |

SSE is simpler, works through all standard HTTP proxies without configuration, and has built-in reconnection. Prefer it unless the client genuinely needs to send data at frequency over the same connection.

## Going further

### Socket.IO

[Socket.IO](https://socket.io/) is a library built on top of WebSockets that adds rooms (broadcasting to named groups of clients), automatic reconnection with exponential backoff, and a fallback to HTTP long polling for environments where WebSockets are unavailable. If you were to continue developing the `broadcastEmitter` + `wss.clients` pattern above, you would eventually rebuild a subset of what Socket.IO provides. It is worth examining as an example of what production WebSocket libraries look like.

### WebTransport

[WebTransport](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport) is an HTTP/3-based API that supports both reliable streams and unreliable datagrams over a single multiplexed connection. It eliminates head-of-line blocking that affects WebSockets (which run over TCP). Browser support is good but Node.js server-side tooling is still maturing. Worth knowing as the direction the platform is heading, but not yet a practical starting point for production features.

## See also

* [[Real-time 1: long polling|Real-time-1-long-polling]]
* [[Real-time 2: SSE|Real-time-2-sse]]
* [[Authentication]]
* [[One server]]
