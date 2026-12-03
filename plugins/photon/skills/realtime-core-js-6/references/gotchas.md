# Gotchas: Realtime Core for JavaScript and TypeScript

Written for `@photonengine/realtime-core` 6.0.3, from the manual pages in `docs/` as fetched 2026-12-02 and the type declarations of the package.

## Symptom and cause

| Symptom | Likely cause |
|---|---|
| `require()` fails, or "Cannot use import statement outside a module" | The package is an ES module. The project needs `"type": "module"`, `.mjs` files or a bundler |
| Under Node.js the connection fails at once | The `ws` package is not installed, or Node.js is older than 22 |
| The `.wasm` file is not found, or answers with 404 | The bundler did not emit `realtimecore.wasm`. Pass its address with `wasm: { url }` or `preloadRealtime({ url })`, see `sdk-install.md` |
| A second `createRealtimeClient()` or `preloadRealtime()` rejects | It passed a `.wasm` location other than the first call. The module loads once |
| `await client.connect()` never returns | The client was created with `autoPump: false` and nothing calls `client.service()`, or the pump was stopped |
| `client.service()` throws | It was called inside an event handler |
| Connection fails with `invalidAuthentication` | The App ID is wrong, is a placeholder, or is not from a Realtime application |
| Connection fails from an `https://` page | `protocol: 'ws'`. Use `'wss'`, the default |
| Connection fails on a company or school network | The standard ports are blocked. Try `useAlternativePorts: true` |
| `connect()` rejects with `alreadyConnected` or `operationPending` | It was called twice, for example on every click or on every render of a component |
| Two clients never meet | Different `appId`, `appVersion`, region, lobby or room name. Or the room is full, closed or not visible |
| `joinRandomRoom` rejects with `noMatchFound` though rooms exist | The filter uses a property that is not in the room's `lobbyProperties`, or `maxPlayers` differs, or the lobby differs |
| An SQL filter matches nothing | The property is not one of `C0` to `C9`, is not listed in `lobbyProperties`, or the room is not in an SQL lobby with that `lobbyName` |
| The room list stays empty | The client is not in a lobby, or it is in a room. A client is in a lobby or in a room, never both. For an SQL lobby, ask with `getRoomList(lobbyName, sqlFilter)` |
| The sender does not get its own event | The default is `receivers: 'others'`. Use `'all'` |
| An event arrives with `data` of an unexpected type | The sender decides the type. Whole numbers arrive as `number`, int64 as `bigint`, a hashtable with other than string keys as a `Map` |
| The `error` event reports `eventPayloadTypeMismatch` | A handler with `asBytes: true` received an event that was sent as a value, not as a `Uint8Array` |
| `sendEvent` throws a `TypeError` | The data holds something that cannot be sent, such as a `Date`, a class instance or a function. The message names the path |
| `sendEvent` throws a `RangeError` | The event code is not from 0 to 255 |
| `sendEvent` or a setter returns `false` | The client is not in a room |
| A late joiner misses an event | Events reach only the players in the room at that moment. Use properties or a cached event |
| A room stops accepting players after a while | Its event cache grew beyond the server's limit. Remove cached events that are out of date |
| A property still has the old value right after `setProperties()` | The change comes back from the server. Read it in `roomPropertiesChanged` |
| A turn or a claim is taken twice | Two clients wrote the same key. Use `setProperties(values, expected)` |
| `player.userId` is empty | The room was not created with `publishUserId: true` |
| A getter of a `Room` throws | The client left that room. Check `room.isActive`, or read `client.room` again |
| A `Player` object does not update | It is a snapshot. Read `room.players` or `room.getPlayer()` again |
| `sendDirect()` returns `0` | No `fallbackRelay: true`, the room has `directMessaging: 'none'`, or the payload is larger than 1199 bytes |
| `directConnectionEstablished` never fires | The web build has no direct connections |
| `reconnect()` rejects | The room has no `playerTtlMs`, the time ran out, or the client is not disconnected. Connect and go back to matchmaking |
| The game disconnects when the tab is in the background | The browser slows timers there. Raise `disconnectTimeoutMs` or run the client in a Web Worker |
| The `warning` event reports a filling queue | The client is serviced too rarely, or it sends more than the connection carries |
| A Node.js script does not exit | A client still runs its pump. Call `client.dispose()` |
| `client.once(name, { timeoutMs })` rejects with something that is not a `RealtimeError` | A timeout rejects with a `DOMException` named `'TimeoutError'` |
| Disconnected with `disconnectByOperationLimit` | Too many operations in a short time. Lower the rate of calls and events |
| `tsc` reports errors in files under `node_modules/@photonengine/realtime-core/dist/`, such as a missing `RoomHost` or `NativeConnectOptions` | The declarations of 6.0.3 refer to internal types that are not shipped. Set `"skipLibCheck": true` in `tsconfig.json`. The project's own code is still checked |
| TypeScript does not accept `properties.map` | The compiler option `noPropertyAccessFromIndexSignature` is on. Write `properties['map']` |

## Mistakes to avoid when writing code

- Names from the older `photon-realtime` SDK, such as `LoadBalancingClient`, `raiseEvent`, `onEvent` overrides or `myRoom()`. They do not exist in this package.
- Names from the C++ and C samples that stand next to the JavaScript samples in the manual, such as `Connect()`, `OnPlayerJoined` or `realtime_send_event()`. The JavaScript names are camelCase and are listed in `api-overview.md`.
- `client.on('event', ...)` for custom events. Custom events use `onEvent`, `onEventRange` and `onAnyEvent`.
- `instanceof RealtimeError` as the only test. Use `isRealtimeError()`, which also works when the package is loaded twice.
- A loop that calls `connect()` again right after a failure. Wait between attempts, and stop when the cause is the credentials, the version or the user limit.
- Treating the master client as a server that the others can trust.

## Known gaps in the manual

- Most pages show C++, C and JavaScript samples together. Some sections describe behaviour only for C++. When a page has no JavaScript sample for something, confirm the name in the type declarations before using it.
- The documentation index at https://doc.photonengine.com/llms.txt describes Realtime Core as a C++ SDK with C and C# bindings and does not name JavaScript. The JavaScript package exists and is described on `bindings/javascript-typescript-api.md`.
- More differences are listed in `sdk-version.md`.
