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
  "status": true if connected, false otherwise (boolean),
  "server": {
    "address": the server hostname (not dynamic) (string),
    "port": the server port (also not dynamic) (integer),
    "password": the server password ("" if not set) (string)
  },
  "user": the user's nickname (string),
  "errorCode": the error code returned from node-irc if applicable, else null (string / null)
}
```
---
### type 'ircError'
This event is fired upon receipt of an error from the IRC server.

This event's payload object is thus:
```
{
  "code": the error code provided by node-irc (string),
  "target": the channel / user that the error is regarding (string),
  "description": a human-readable summary of the error (string),
  "raw": the complete object returned by node-irc (https://node-irc.readthedocs.io/en/latest/API.html#'raw') (object)
}
```
---
### type 'message'
This event is fired upon receipt of a PRIVMSG, NOTICE, ACTION, or upon the changing of a channel TOPIC.

This event's payload object is thus:
```
{
  "type": "text" if a PRIVMSG or NOTICE, "action" if an ACTION, or "topic" if a TOPIC change (string),
  "channel": either the channel if a channel message, or the sender's nickname if a private message (string) (NOTICEs from the server are attributed to the "!sys" channel),
  "sender": the nickname of the sender (string) (NOTICEs from the server are attributed to the "[SERVER]" user) (for TOPICs, the sender is the user who set the topic),
  "content": the contents of the message (string),
  "raw": the complete object returned by node-irc (https://node-irc.readthedocs.io/en/latest/API.html#'raw') (object)
}
```
---
### type 'namesList'
This event is fired when we have a complete NAMES list.

This event's payload object is thus:
```
{
  "channel": the name of the channel of the names list (string),
  "list": an array object, with each index being a user's nickname (string) with a value of "", "&", "@", or "~" (string)
}
```
---
### type 'user'
This event is fired when a user JOINs, PARTs, QUITs, or changes their NICK.

This event's payload object is thus:
```
{
  "action": "join", "part", "quit", or "nick", respective of action (string),
  "nickname": the user's nickname (string) OR a list of strings (length 2), index 0 being the old nick and 1 being the new nick (array), if the action was "nick",
  "channel": the channel affected by this event (if the user QUIT (or changed NICK on) multiple channels, this event will actually be fired multiple times; once per channel) (string),
  "raw": the complete object returned by node-irc (https://node-irc.readthedocs.io/en/latest/API.html#'raw') (object)
}
```