# Client rules: Realtime Core for JavaScript and TypeScript

Written for `@photonengine/realtime-core` 6.0.3, from the manual pages in `docs/` as fetched 2026-12-02 and the type declarations of the package. The package ships no agent guide. Each group names its manual page.

## What Realtime Core does and does not do

(`realtime-core-intro.md`, `reference/glossary.md`)

- It connects clients, matches them into rooms, and passes events and properties between the clients of a room. It does not synchronize game objects, predict, interpolate or run game logic on a server. That is the game's own code, or a product such as Fusion or Quantum.
- The master client is one of the players, chosen by the server. It is not an authority. Use it for logic that must run once, such as starting a match. Every client can send any event and set any property, so a plain room gives no cheat protection.
- When the master client leaves, the server picks another one. Handle `masterClientChanged`, and keep the state the new master needs in room properties, not only in the old master's memory.

## The pump

(`bindings/javascript-typescript-api.md`, `manual/client-and-service-loop.md`)

- Nothing happens until the client is serviced: no packet is read, no promise settles, no event fires. By default a timer does this every 16 ms. Leave it on unless the game has its own loop.
- With `autoPump: false`, call `client.service()` once per frame. Without that call an `await client.connect()` never returns.
- Never call `client.service()` inside an event handler. It throws.
- Do not stop the pump or block the event loop for long while connected. The server drops a client that stays silent longer than `disconnectTimeoutMs`, 10 seconds by default.
- A browser tab in the background runs timers once a second, and after five minutes once a minute. If the game must stay connected there, raise `disconnectTimeoutMs` or run the client in a Web Worker.
- Dispose every client with `client.dispose()`. Under Node.js a client with a running pump keeps the process alive. After `dispose()` almost every member throws.

## Operations and errors

(`manual/asynchronous-operations.md`, `manual/errors-and-disconnects.md`)

- `connect`, `disconnect`, `reconnect`, the region, lobby and room calls and `findFriends` return promises. Await each one or attach a `catch`. A rejected promise that nobody handles is an unhandled rejection.
- A failed operation rejects with a `RealtimeError`. Read `error.code`, a string such as `'roomNotFound'`. Test with `isRealtimeError(error)`, not with `instanceof`, and throw anything else again: it is a bug in the calling code.
- Do not start the same operation again while it is pending. It rejects with `'operationPending'`. `connect()` on a client that is not disconnected rejects with `'alreadyConnected'`.
- Follow the order: create the client, subscribe to events, connect, then create or join a room, then send. `sendEvent`, the property setters and the room setters are not promises. They return `false`, or `0` for `sendDirect`, when nothing was sent, for example outside a room.
- Misuse throws at once and is not a `RealtimeError`: a `RangeError` for an event code above 255, a `TypeError` for a value that cannot be sent, an `Error` for a disposed client.
- Do not retry a failure of credentials, version or configuration unchanged. See the table of disconnect causes in `api-overview.md`.

## Connection

(`manual/connection-and-regions.md`, `manual/configuration.md`)

- The transport is WebSocket only. `protocol` is `'wss'`, the default, or `'ws'`. A page served over `https://` must use `'wss'`. There is no UDP and no TCP.
- There is no best-region mode. With `regionSelection: 'default'` the name server picks the region. To let the player choose, create the client with `regionSelection: 'select'` and use `availableRegions()` and `selectRegion()`, in the order shown in `common-tasks.md`.
- Clients in different regions never meet. Neither do clients with a different `appVersion`.
- Subscribe to `disconnected` before connecting. It also fires for the client's own `disconnect()`, with the cause `'none'`.
- Give each player a stable `auth.userId` when the game uses friends, reserved slots or rejoining. Without one the server assigns a random ID on each connect.
- `reconnect()` works only while disconnected, and brings the player back into the last room only if that room has a `playerTtlMs` other than 0 and the time has not run out.

## Rooms and matchmaking

(`manual/rooms-and-players.md`, `manual/lobbies-and-matchmaking.md`, `manual/sql-lobby-matchmaking.md`)

- For "play now", use `joinRandomOrCreateRoom(createOptions, matchmakingOptions)`. The server closes the gap between "no room found" and "create". Do not write `joinRandomRoom` followed by `createRoom` for a plain filter.
- A property is visible to matchmaking and to the room list only if its key is in `lobbyProperties`. A `filter` on any other property never matches.
- Keep the lobby properties few and small. They are sent with every update of the room list.
- With an SQL lobby there is no atomic join-or-create. Use `joinRandomRoom` with `lobby: 'sqlLobby'` and `sqlFilter`, catch `'noMatchFound'`, then `createRoom`. Only the keys `C0` to `C9` can be queried, with string or integer values.
- `client.room` is `null` outside a room. A `Room` object is live while the client is in the room. After leaving, its getters throw: check `room.isActive`, and do not keep an old `Room`.
- `room.players`, `room.getPlayer()` and `client.localPlayer` return snapshots. Read them again after an event. Do not keep a `Player` object and expect it to change.
- A player's `userId` is empty for the other players unless the room was created with `publishUserId: true`.
- Player numbers are never used twice in a room. Do not use them as an index into an array.

## Events

(`manual/events/custom-events.md`, `manual/events/event-caching.md`, `manual/events/structured-payloads.md`)

- An event code is a number from 0 to 255. Define the codes of the game in one place as constants.
- The default receivers are the other players. The sender does not receive its own event unless `receivers: 'all'` is set. `targetPlayers` wins over `interestGroup`, and a non-zero `interestGroup` wins over `receivers`.
- An event reaches only the players that are in the room at that moment. State that a late joiner needs belongs in room or player properties, or in a cached event.
- Events are reliable by default. Use `reliable: false` for frequent updates that the next update replaces, such as positions. Order is kept only within one `channel`.
- A received `data` is whatever the sender put in. Check it before use, with `typeof`, `instanceof` or `Array.isArray()`. In TypeScript it has the type `RealtimeValue` and must be narrowed.
- Send a `Uint8Array` for raw bytes, and receive it with `{ asBytes: true }`. A handler with `asBytes` does not get structured payloads.
- Send plain values: numbers, strings, booleans, `bigint`, typed arrays, arrays, plain objects, `Map`. A `Date`, a class instance or a function throws a `TypeError`. Use the helpers `byte()`, `int16()`, `float()` and so on only when a client in another language expects that exact type.
- Use event caching sparingly. Every join replays the whole cache, and the server closes a room for new joins when its cache grows beyond the server's limit. Remove cached events that are out of date.
- Stay below the message rate of the plan. Do not send an event per frame per object. Send at a fixed lower rate and combine values into one event.

## Properties

(`manual/custom-properties.md`)

- Room properties: `room.setProperties()`. Properties of the local player: `client.setPlayerProperties()`. A client can set only its own player properties.
- The setters return whether the request was sent. The new value is in place when `roomPropertiesChanged` or `playerPropertiesChanged` fires, also on the client that set it. Do not read the property back on the next line and expect the new value.
- The change events carry only the keys that changed.
- When two clients may write the same key, such as a turn counter or a claim on an item, use the compare-and-swap form `room.setProperties(values, expected)`. On `propertiesChangeFailed`, read the current value and decide again.
- Property keys are strings.

## Direct messaging

(`manual/direct-messaging.md`)

- A web client has no peer-to-peer connection. `sendDirect()` sends only with `fallbackRelay: true` and then goes through the server. Without it nothing is sent and the result is `0`.
- The room must be created with `directMessaging: 'allToAll'` or `'masterToAll'`. The payload is a `Uint8Array` of at most 1199 bytes.
- For a game that runs only on the web, `sendEvent()` does the same with more options. Use direct messaging only to talk to native clients that use it.

## Not available in the web build

(`bindings/javascript-typescript-api.md`, "Web Build Differences")

UDP and TCP, best-region selection by ping, peer-to-peer direct connections, Voice, a background send and receive thread, and functions to configure logging. Do not write code that needs them, and do not carry over C++ or C names from the manual's other samples.
