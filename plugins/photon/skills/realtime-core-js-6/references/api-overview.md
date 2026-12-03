# API overview: Realtime Core for JavaScript and TypeScript

Written for `@photonengine/realtime-core` 6.0.3, from the type declarations of the package (`dist/*.d.ts`) and the manual pages in `docs/`. This is a summary. The type declarations in the project are the exact API of the installed version, see "Looking up a name" in `project-layout.md`.

Everything is imported from `@photonengine/realtime-core`.

## Functions

| Function | Result |
|---|---|
| `createRealtimeClient(options)` | `Promise<RealtimeClient>`. Loads the WebAssembly module on the first call |
| `preloadRealtime(wasm?)` | `Promise<void>`. Loads the module ahead of time. Optional |
| `getVersion()` | `Promise<{ native, protocol }>` |
| `isRealtimeError(value)` | Type guard for `RealtimeError` |

## Options of `createRealtimeClient`

| Option | Default | Meaning |
|---|---|---|
| `appId` | required | The App ID of a Realtime application |
| `appVersion` | required | A string such as `'1.0'`. Clients with different values do not meet |
| `protocol` | `'wss'` | `'wss'` or `'ws'` |
| `useAlternativePorts` | `false` | For networks that block the standard ports |
| `regionSelection` | `'default'` | `'default'`: the name server picks. `'select'`: the code calls `selectRegion()` |
| `autoLobbyStats` | `false` | Receive the `lobbyStats` event without asking |
| `disconnectTimeoutMs` | `10000` | Silence after which the connection counts as lost |
| `pingIntervalMs` | `2000` | Time between pings while idle |
| `autoPump` | `true` | `true`, `{ intervalMs }` or `false`. See `client-rules.md` |
| `wasm` | none | `{ url }`, `{ binary }` or `{ locateFile }`. See `sdk-install.md` |

`enableCrc`, `sentCountAllowance`, `quickResendAttempts` and `limitOfUnreliableCommands` exist as well. The manual describes them as settings for UDP that have no effect over WebSocket. `client.config` reads and writes the tuning values of a live client, see [`manual/configuration.md`](docs/manual/configuration.md).

## `RealtimeClient`

**Operations that return a promise.** Each rejects with a `RealtimeError`.

| Method | Resolves with |
|---|---|
| `connect(options?)` | nothing. Options: `auth`, `username`, `serverAddress` |
| `disconnect()` | nothing. Leaves the room first |
| `reconnect()` | nothing. Rejoins the last room when possible |
| `availableRegions()` | `RegionInfo[]`: `{ code, server }` |
| `selectRegion(code)` | nothing |
| `joinLobby(name?, type?)`, `leaveLobby()` | nothing |
| `getLobbyStats()` | `LobbyStats[]`: `{ name, type, peerCount, roomCount }` |
| `getRoomList(lobbyName, sqlFilter)` | `RoomListing[]`. For an SQL lobby |
| `createRoom(name?, options?)` | `Room`. An empty name lets the server choose one |
| `joinRoom(name, options?)` | `Room`. Options: `rejoin`, `expectedUsers` |
| `joinOrCreateRoom(name, createOptions?, joinOptions?)` | `Room`. `rejoin` is not allowed here |
| `joinRandomRoom(matchmakingOptions?)` | `Room` |
| `joinRandomOrCreateRoom(createOptions?, matchmakingOptions?)` | `Room` |
| `leaveRoom(willComeBack?)` | nothing. `true` keeps the slot in a room with a player TTL |
| `findFriends(userIds)` | `FriendInfo[]`: `{ userId, isOnline, roomName, isInRoom }` |

**Calls that return at once.**

| Method | Returns |
|---|---|
| `sendEvent(code, data, options?)` | `boolean`: queued or not |
| `sendDirect(data, options?)` | `number` of recipients |
| `setPlayerProperties(properties)`, `removePlayerProperties(keys)` | `boolean`: sent or not |
| `changeGroups(remove, add)` | `boolean`. Interest groups 1 to 255 |
| `sendCustomAuthData(auth)` | `boolean` |
| `setPlayerName(name)`, `setAutoJoinLobby(enabled)`, `fetchServerTimestamp()` | nothing |
| `setTrafficStatsEnabled(enabled)`, `resetTrafficStats()`, `resetTrafficStatsMaximumCounters()` | nothing |
| `vitalStatsToString(all?)` | `string` |
| `service()` | nothing. Only with `autoPump: false` |
| `dispose()` | nothing |

**Getters.** `state`, `isConnected`, `isInRoom`, `isInLobby`, `disconnectCause`, `bestRegion`, `userId`, `serverTime`, `masterServerAddress`, `localPlayer`, `room`, `cachedRoomList`, `friendList`, `friendListAge`, `stats`, `trafficStatsIncoming`, `trafficStatsOutgoing`, `trafficStatsGameLevel`, `isDisposed`, `config`, `pump`.

- `state` is one of `'disconnected'`, `'connecting'`, `'connected'`, `'joiningRoom'`, `'inRoom'`, `'leavingRoom'`, `'disconnecting'`.
- `pump` has `isRunning`, `intervalMs`, `start(intervalMs?)` and `stop()`.
- `serverTime` is in milliseconds and wraps around after about 24.8 days. Compare two values as the manual shows, see [`manual/configuration.md`](docs/manual/configuration.md).

## Subscriptions

| Method | Meaning |
|---|---|
| `on(name, handler, options?)` | Subscribes to a client event. Returns a function that unsubscribes. Options: `once`, `signal` |
| `off(name, handler)` | Removes a handler by reference |
| `once(name, options?)` | Promise of the next occurrence. Options: `timeoutMs`, `signal`. A timeout rejects with a `DOMException` named `'TimeoutError'` |
| `onEvent(code, handler, options?)` | Custom events with one code |
| `onEventRange(firstCode, lastCode, handler, options?)` | Custom events with a code in the range, both ends included |
| `onAnyEvent(handler, options?)` | Every custom event |

A custom event handler gets `{ code, senderNumber, data }`. Its options are `once`, `signal` and `asBytes`.

## Client events

| Event | Payload |
|---|---|
| `disconnected` | `{ cause }` |
| `error` | a `RealtimeError`, for a failure outside a pending operation |
| `warning` | `{ code, message }` |
| `roomJoined`, `roomLeft` | none |
| `playerJoined` | `{ player }` |
| `playerLeft` | `{ playerNumber, isInactive }` |
| `masterClientChanged` | `{ newMasterNumber, oldMasterNumber }` |
| `roomPropertiesChanged` | `{ changed }` |
| `playerPropertiesChanged` | `{ playerNumber, changed }` |
| `propertiesChangeFailed` | none |
| `roomListUpdated` | `{ rooms }` |
| `lobbyStats` | `{ stats }` |
| `appStatsUpdated` | none |
| `customAuthStep` | `{ data }`, an object of strings |
| `directMessage` | `{ senderNumber, data, isRelay }` |
| `directConnectionEstablished`, `directConnectionFailed` | `{ playerNumber }`. Never fire in the web build |

## `Room`

- **Getters:** `isActive`, `name`, `playerCount`, `maxPlayers`, `isOpen`, `isVisible`, `customProperties`, `players`, `masterClientNumber`, `isMasterClient`, `playerTtlMs`, `emptyRoomTtlMs`, `publishUserId`, `directMode`, `expectedUsers`, `lobbyProperties`, `suppressRoomEvents`, `plugins`.
- **Methods:** `getPlayer(playerNumber)`, `setOpen(open)`, `setVisible(visible)`, `setMaxPlayers(maxPlayers)`, `setProperties(properties, expected?)`, `removeProperties(keys)`, `setLobbyProperties(keys)`, `setExpectedUsers(userIds)`, `setMasterClient(playerNumber)`. Each setter returns whether the request was sent.
- **`Player`:** `{ number, name, userId, customProperties, isInactive, isMasterClient }`.
- **`RoomListing`:** `{ name, playerCount, maxPlayers, isOpen, directMessaging, customProperties }`.

## Options for creating a room

| Option | Default | Meaning |
|---|---|---|
| `isVisible` | `true` | Listed in the lobby and found by random matchmaking |
| `isOpen` | `true` | Accepts new players |
| `maxPlayers` | `0` | 0 to 255. `0` is no limit |
| `customProperties` | `{}` | Initial room properties |
| `lobbyProperties` | `[]` | Keys of the properties that the lobby and matchmaking see |
| `lobbyName`, `lobby` | `''`, `'default'` | The lobby of the room. `lobby` is `'default'` or `'sqlLobby'` |
| `playerTtlMs` | `0` | How long a player who left stays as inactive. `-1` is forever |
| `emptyRoomTtlMs` | `0` | How long an empty room stays. At most 300000 on the Photon Cloud |
| `suppressRoomEvents` | `false` | No `playerJoined` and `playerLeft` events |
| `publishUserId` | `false` | The players see each other's `userId` |
| `directMessaging` | `'none'` | `'none'`, `'allToAll'` or `'masterToAll'` |
| `plugins` | `[]` | Names of server plugins |
| `expectedUsers` | `[]` | User IDs to keep a slot for |

## Options for random matchmaking

`filter` (exact match on lobby properties), `maxPlayers` (`0` is any), `mode` (`'fillRoom'`, the default, `'serialMatching'` or `'randomMatching'`), `lobbyName`, `lobby`, `sqlFilter`, `expectedUsers`.

## Options for `sendEvent`

| Option | Default | Meaning |
|---|---|---|
| `reliable` | `true` | Sent again until it arrives |
| `channel` | `0` | 0 to 255. Order is kept within a channel |
| `receivers` | `'others'` | `'others'`, `'all'` or `'masterClient'` |
| `targetPlayers` | none | Player numbers. Wins over `receivers` and `interestGroup` |
| `interestGroup` | `0` | `0` reaches everyone. Another value reaches the players in that group |
| `caching` | `'doNotCache'` | `'addToRoomCache'`, `'addToRoomCacheGlobal'`, `'removeFromRoomCache'`, `'removeFromRoomCacheForActorsLeft'` |
| `encrypt` | `false` | Encrypts the payload |

Options for `sendDirect`: `targetPlayers`, `receivers`, `fallbackRelay`.

## Values

What can be sent as event data, as a property value or in a filter, and the Photon type it becomes:

| JavaScript value | Photon type |
|---|---|
| `null`, `undefined` | null |
| `boolean` | bool |
| whole `number` within 32 bits | int32 |
| any other `number` | double |
| `bigint` | int64. Read back as `bigint` |
| `string` | string |
| `Uint8Array` | byte[] |
| `Int16Array`, `Int32Array`, `BigInt64Array`, `Float32Array`, `Float64Array` | the matching array |
| `Array` | object[], whatever it holds |
| plain object | hashtable with string keys |
| `Map` | hashtable with keys of other types |

Helpers that force a type: `bool()`, `byte()`, `int16()`, `int32()`, `int64()`, `float()`, `double()`, `strings([...])`, `bools([...])`, `dictionary(keyType, entries)`, `custom(code, bytes)`. A received custom type is a `CustomValue` with `code` and `data`. The width of a whole number is not kept: `byte(5)` is read back as `5`. See [`reference/data-types.md`](docs/reference/data-types.md).

## Errors

A `RealtimeError` has `code`, `codeValue` and `message`. Codes by group:

| Group | Codes |
|---|---|
| Connection | `connectionFailed`, `disconnected`, `serverFull`, `notConnected`, `alreadyConnected` |
| Authentication | `invalidAuthentication`, `customAuthenticationFailed`, `authenticationTicketExpired`, `maxCcuReached`, `invalidRegion`, `clientVersionTooOld` |
| Rooms | `roomFull`, `roomClosed`, `roomNotFound`, `roomAlreadyExists`, `noMatchFound`, `alreadyJoined`, `slotError`, `notInRoom`, `alreadyInRoom`, `rejoinNotFound`, `userExcluded` |
| Operations | `operationDenied`, `operationInvalid`, `operationLimitReached`, `operationPending`, `requestFailed`, `invalidArgument` |
| Server | `internalServerError`, `pluginError` |
| Events | `eventEncodeFailed`, `eventDecodeFailed`, `eventPayloadTypeMismatch` |
| Other | `unknown`. `codeValue` still has the number |

Each operation has a type with the codes it can report: `ConnectErrorCode`, `DisconnectErrorCode`, `RegionErrorCode`, `LobbyErrorCode`, `RoomListErrorCode`, `CreateRoomErrorCode`, `JoinRoomErrorCode`, `LeaveRoomErrorCode`, `FindFriendsErrorCode`, and `ClientErrorCode` for the `error` event. See [`reference/enums.md`](docs/reference/enums.md).

## Disconnect causes

The `cause` of the `disconnected` event, also in `client.disconnectCause`. From [`manual/errors-and-disconnects.md`](docs/manual/errors-and-disconnects.md).

| Cause | What to do |
|---|---|
| `none` | The client's own `disconnect()`. Nothing |
| `timeoutDisconnect` | `reconnect()` |
| `exception`, `exceptionOnConnect`, `disconnectByServer` | Reconnect with a growing delay |
| `disconnectByServerLogic` | Usually on purpose. Tell the player. Do not reconnect by itself |
| `disconnectByServerUserLimit`, `maxCcuReached` | The app's limit of users is reached. Try later. The limit is raised in the Photon Dashboard |
| `disconnectByOperationLimit` | The client called too often. Lower the rate, then reconnect |
| `invalidAuthentication`, `customAuthenticationFailed`, `authenticationTicketExpired` | Fix or renew the credentials, then connect |
| `invalidRegion` | Choose another region |
| `operationNotAllowedInCurrentState` | A call in the wrong order. Fix the code |
| `clientVersionTooOld`, `clientVersionInvalid`, `dashboardVersionInvalid` | Fix the version or the dashboard settings |

## Warnings

The `warning` event reports a queue that fills up: `outgoingReliableQueueFilling`, `outgoingUnreliableQueueFilling`, `outgoingAcksQueueFilling`, `incomingReliableQueueFilling`, `incomingUnreliableQueueFilling`, `sentQueueFilling`. The client is serviced too rarely, sends too much, or the server does not acknowledge. Log them.
