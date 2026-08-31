**Summary**: An HTTP server cannot push data to a browser on its own: requests always originate from the client. Long polling is the first technique that gives the illusion of server-initiated updates, by holding requests open until data is ready rather than responding immediately with nothing.

**What you'll learn:**
- Why polling on an interval wastes resources
- How long polling works and how to implement it in Express
- How to write a matching client that reconnects automatically
- What limitation motivates the next technique (SSE)

---

*This is part 1 of a three-part series. Next: [[Real-time 2: SSE|Real-time-2-sse]]*

---

## The problem: HTTP is pull-only

A browser learns about new data in one of two ways: either the user triggers an action (navigation, form submit), or the app polls the server on a timer. Timer polling is a possible starting point:

```typescript
// Client-side code: polling every 3 seconds
setInterval(async () => {
  const response = await fetch("/api/notifications/count");
  const { count } = await response.json();
  setCount(count);
}, 3_000);
```

This works, but every HTTP call opens a new TCP connection, sends full HTTP headers, and receives a response that usually says "nothing changed". Under any real load, this is expensive on both ends.

## Long polling

Long polling trades connection churn for connection holding. Instead of responding immediately, the server keeps the request open until it has something to say, then responds and closes the connection. The client reconnects immediately after receiving the response.

```
Client                    Server
  |--- GET /poll ---------->|
  |                         | (waiting for data...)
  |                         | (waiting for data...)
  |                         | (new notification arrives)
  |<-- 200 { count: 3 } ----|
  |--- GET /poll ---------->|  (immediately reconnects)
  |                         |
```

The server needs a way to signal waiting handlers when new data arrives. A Node.js `EventEmitter` is the simplest approach for a single-process server:

```typescript
// src/express/helpers/notificationEmitter.ts
import { EventEmitter } from "node:events";

export const notificationEmitter = new EventEmitter();
```

The poll handler subscribes to that emitter and responds as soon as an event fires. A timeout prevents the connection from hanging indefinitely (proxies and load balancers close idle connections after 30–90 seconds):

```typescript
import type { RequestHandler } from "express";
import { notificationEmitter } from "../../helpers/notificationEmitter";

const pollNotifications: RequestHandler = (req, res) => {
  const timeout = setTimeout(() => {
    res.sendStatus(204); // nothing new: client should reconnect
  }, 25_000);

  const onUpdate = (count: number) => {
    clearTimeout(timeout);
    res.json({ count });
  };

  notificationEmitter.once("update", onUpdate);

  req.on("close", () => {
    clearTimeout(timeout);
    notificationEmitter.removeListener("update", onUpdate);
  });
};
```

Any action that produces a notification emits the event:

```typescript
import { notificationEmitter } from "../../helpers/notificationEmitter";

// Inside an action handler that creates a new message, for example:
notificationEmitter.emit("update", newCount);
```

Route registration is standard:

```typescript
router.get("/api/notifications/poll", authActions.verifyAccessToken, notificationActions.pollNotifications);
```

## Client implementation

The client reconnects immediately after each response, whether it carried data or a 204 timeout:

```typescript
async function poll(signal: AbortSignal, onUpdate: (count: number) => void) {
  while (!signal.aborted) {
    try {
      const response = await fetch("/api/notifications/poll", { signal });

      if (response.status === 200) {
        const { count } = await response.json();
        onUpdate(count);
      }
      // 204 or any other status: just reconnect
    } catch {
      // fetch was aborted on unmount: stop the loop
      break;
    }
  }
}
```

In a React component, wire it up in a `useEffect`:

```tsx
const [count, setCount] = useState(0);

useEffect(() => {
  const controller = new AbortController();
  poll(controller.signal, setCount);
  return () => controller.abort();
}, []);
```

## CSRF

The poll endpoint is a `GET` request. The CSRF middleware skips safe methods (`GET`, `HEAD`, `OPTIONS`), so no `X-CSRF-Token` header is required.

## Limitations

Long polling works within the constraints of standard HTTP:

- **Connection churn**: every update closes the connection and requires a new one. Under high message frequency the overhead is similar to regular polling.
- **Scalability boundary**: the `EventEmitter` is in-process. If the server runs as multiple processes or machines, an emitter on one process cannot wake a handler on another. A message broker (Redis pub/sub, etc.) is needed for horizontal scaling (out of scope of this document).
- **One direction**: the server sends data to the client by responding to the client's request. The client cannot use the same connection to send data to the server at the same time.

The connection churn problem is what the next technique eliminates.

## See also

* [[Real-time 2: SSE|real-time-2-sse]]: one persistent connection, no reconnection overhead
* [[Real-time 3: WebSockets|real-time-3-websockets]]: bidirectional communication
* [[Express API and validation]]
* [[Contracts and verification]]
