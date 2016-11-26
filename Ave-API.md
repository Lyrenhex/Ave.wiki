**This is a proactive document detailing features that are currently in development.**

Ave, by default, maintains an event-driven API, allowing for the development of listeners, using an exposed WebSocket server.

By default, the websocket server operates on `ws://localhost:5673`.

All events are of the following form (in JSON):
```
{
  "instance": integer identifying the server instance that the event originated from,
  "type": string with the event name (see below; 'connect', etc.),
  "payload": { ... event data ... }
}
```

## Events

### type 'connect'

This event is fired once the client has either:

- connected to the server, and the server has acknowledged the connection,
- failed to connect to the server, or
- lost connection to the server.

This event's payload object is thus:
```
{
  "status": true if connected, false otherwise,
  "server": {
    "address": the server hostname (not dynamic),
    "port": the server port (also not dynamic),
    "password": the server password ("" if not set)
  },
  "errorCode": the error code returned from node-irc if applicable, else null
}
```