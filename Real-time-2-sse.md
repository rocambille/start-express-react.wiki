**Summary**: Server-Sent Events (SSE) keep a single HTTP connection open for the lifetime of the session. The server pushes events down that connection at will, eliminating the reconnection overhead of long polling. SSE is the right choice whenever data flows from server to client only.

**What you'll learn:**
- How a persistent `text/event-stream` response works
- How to implement an SSE endpoint in Express
- How to consume events with the browser's `EventSource` API
- Why CSRF behaves differently with SSE
- What limitation motivates the next technique (WebSockets)

---

*Part 2 of a three-part series. Previous: [[Real-time 1: long polling|Real-time-1-long-polling]] · Next: [[Real-time 3: WebSockets|Real-time-3-websockets]]*

---

## The problem left by long polling

Long polling sends a new HTTP request for every event. At 10 events per second, that is 10 TCP connections per second, 10 TLS handshakes, 10 sets of request headers. Under sustained traffic the overhead accumulates.

SSE solves this by inverting the model: the client opens one connection and keeps it open. The server writes to that connection whenever it has data.

## How SSE works

An SSE response is a plain HTTP response with:

- `Content-Type: text/event-stream`
- The connection held open
- Data written in the format `data: <payload>\n\n`

> [!IMPORTANT]
> The double newline `\n\n` is critical: the first `\n` closes the `data: <payload>` line, and the second `\n` marks the end of the event (with an empty line before the next event). If you omit the second `\n`, the browser will not separate the events and will treat them as a single message.

The browser's built-in `EventSource` object handles reconnection if the connection drops.

```
Client                       Server
  |--- GET /stream ----------->|
  |<-- 200 (headers only) -----|
  |<-- data: {...} ------------|  (pushed whenever ready)
  |<-- data: {...} ------------|
  |<-- data: {...} ------------|
  |                            |  (connection stays open)
```

## Express implementation

Re-using the `notificationEmitter` from Part 1:

```typescript
import type { RequestHandler } from "express";
import { notificationEmitter } from "../../helpers/notificationEmitter";

const streamNotifications: RequestHandler = (req, res) => {
  res.setHeader("Content-Type", "text/event-stream");
  res.setHeader("Cache-Control", "no-cache");
  res.setHeader("Connection", "keep-alive");
  res.flushHeaders(); // send headers immediately; keep body open

  const send = (count: number) =>
    res.write(`data: ${JSON.stringify({ count })}\n\n`);

  notificationEmitter.on("update", send);

  req.on("close", () => {
    notificationEmitter.off("update", send);
  });
};
```

Route registration:

```typescript
router.get("/api/notifications/stream", authActions.verifyAccessToken, notificationActions.streamNotifications);
```

> [!NOTE]
> If the server runs behind an Nginx proxy, add `X-Accel-Buffering: no` to the response headers. Nginx buffers responses by default; buffering breaks SSE because data never reaches the browser until the buffer fills.

## Client implementation

The browser's `EventSource` API handles the connection, parsing, and automatic reconnection:

```typescript
const source = new EventSource("/api/notifications/stream");

source.onmessage = (event) => {
  const { count } = JSON.parse(event.data);
  onUpdate(count);
};

source.onerror = () => {
  // EventSource reconnects automatically after an error
  // onerror fires on each failed attempt: no manual logic needed
};
```

In a React component:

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

`EventSource` does not support custom request headers. The standard `X-CSRF-Token` header pattern used by `apiMutate()` cannot be applied here.

This is acceptable because `EventSource` only issues `GET` requests, and the CSRF middleware skips safe methods. SSE endpoints are inherently read-only and never mutate server state, so they do not require CSRF protection.

Authentication still applies. The `GET /api/notifications/stream` route runs `verifyAccessToken`, which reads the JWT from the cookie. Cookies are sent automatically by the browser on every request, including `EventSource` connections.

## Named events

SSE supports named event types. The server writes `event: <name>\n` before `data:`, and the client listens with `source.addEventListener`:

```typescript
// Server
res.write(`event: mention\ndata: ${JSON.stringify({ from: "alice" })}\n\n`);
res.write(`event: like\ndata: ${JSON.stringify({ post: 42 })}\n\n`);
```

> [!IMPORTANT]
> Note that `event:` must precede `data:` on a separate line, and that there must be a blank line between events (hence the use of `\n` and `\n\n` to separate lines and events). Otherwise, the browser will not be able to separate the events and will treat them as a single message.

```typescript
// Client
source.addEventListener("mention", (event) => { ... });
source.addEventListener("like", (event) => { ... });
```

This allows multiplexing several notification types over a single connection.

## Limitations

- **Server-to-client only**: the client cannot send data to the server over the SSE connection. Any client-initiated action still requires a separate `fetch` call.
- **Single direction is often enough**: chat aside, most real-time features (notifications, live counters, activity feeds) are server-push only. SSE is frequently the right final answer rather than an intermediate step.
- **Same scalability boundary as long polling**: the `notificationEmitter` is in-process. Multiple server instances require a message broker.

If the client needs to send data at high frequency over the same connection, and a separate `fetch` per message is too heavyweight, that is where WebSockets become relevant.

## See also

* [[Real-time 1: long polling|real-time-1-long-polling]]: the baseline this technique replaces
* [[Real-time 3: WebSockets|real-time-3-websockets]]: bidirectional communication
* [[Express API and validation]]
* [[Authentication]]
