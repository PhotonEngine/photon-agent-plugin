# Project layout: Realtime Core for JavaScript and TypeScript

Written for `@photonengine/realtime-core` 6.0.3. Sources: the npm package of that version and the manual pages named below.

## Paths

| Path | What it is |
|---|---|
| `node_modules/@photonengine/realtime-core/` | The SDK. Do not edit files in it. An install replaces the folder |
| `.../package.json` | Its presence shows that the SDK is installed. `version` is the installed version |
| `.../README.md` | Short overview from the package |
| `.../dist/index.d.ts` | The list of everything the package exports |
| `.../dist/RealtimeClient.d.ts` | `createRealtimeClient`, `preloadRealtime`, the `RealtimeClient` class with every method and getter |
| `.../dist/Room.d.ts` | The `Room` class |
| `.../dist/events.d.ts` | `ClientEvents`: every event name with its payload. Listener options |
| `.../dist/enums.d.ts` | Every enum as a union of strings, with the numeric tables. The error codes of each operation |
| `.../dist/errors.d.ts` | `RealtimeError`, `isRealtimeError` |
| `.../dist/values.d.ts` | The value helpers and the type `RealtimeValue` |
| `.../dist/types/` | One file per option or data type: `ClientOptions`, `ConnectOptions`, `CreateRoomOptions`, `JoinRoomOptions`, `MatchmakingOptions`, `EventOptions`, `DirectMessageOptions`, `AuthenticationValues`, `Player`, `RoomListing`, `FriendInfo`, `RegionInfo`, `LobbyStats`, `NetworkStats`, `TrafficStats`, `TrafficStatsGameLevel` |
| `.../dist/native/realtimecore.wasm`, `realtimecore.mjs` | The WebAssembly module and its loader |
| `.../dist/integration.d.ts`, `dist/options.d.ts`, `dist/native/NativeModule.d.ts` | Internal or for packages that embed the module. Not for game code |
| The project's `package.json` | Lists `@photonengine/realtime-core`, and `ws` for Node.js. Needs `"type": "module"` unless a bundler is used |

## Looking up a name

There is no generated API reference for JavaScript online. Use, in this order:

1. `api-overview.md`, for the common names.
2. The packaged manual in `docs/`, through `doc-map.md`. Read the JavaScript sample of the page.
3. The type declarations in the project, from the table above. They are the API of the installed version and have a comment on most members. Search them, for example for `joinRandomRoom` in `dist/RealtimeClient.d.ts` or for an event name in `dist/events.d.ts`.

Where the manual and the type declarations differ, the type declarations are right. A name found in neither is unconfirmed. In a TypeScript project, `npx tsc --noEmit` shows a wrong name or option as an error. The project's `tsconfig.json` needs `"skipLibCheck": true`, see `gotchas.md`.

## The App ID: works out of the box

- The App ID is the option `appId` of `createRealtimeClient()`, together with `appVersion`. Both are required.
- Keep both in one module of the project, for example `src/photon-config.ts`, and import them where the client is created. The built or started app must play online when started normally. Never make online play depend only on an environment variable, a command-line argument or a file the user must create.
- An override is fine as long as the default works, for example a build-time variable of the bundler or `process.env` under Node.js, used when it is set.
- In a browser app the App ID is part of the delivered code. It identifies the app and is not a secret. Secrets of an authentication provider stay on the server and never go into client code, see [`manual/authentication.md`](docs/manual/authentication.md).
- The app must be created in the Photon Dashboard as a **Realtime** application. Getting the App ID belongs to the `photon-get-started` skill.
- Do not invent an App ID and do not leave a placeholder such as `'your-app-id'` in the code without saying so.
- Clients meet only when `appId`, `appVersion` and the region are the same.

## Where the client lives

- Create one client per player session with `createRealtimeClient()` and keep it in one module or object. Do not create a client per screen or per request.
- Subscribe to events once, right after creating the client, and keep the unsubscribe functions or an `AbortController` to remove them.
- Dispose the client when the session ends: `client.dispose()`. In the browser also on page unload, under Node.js before the process should exit.
- The automatic pump is a timer. A game with its own loop can create the client with `autoPump: false` and call `client.service()` once per frame, see `client-rules.md`.

## Testing with several clients

- **Node.js:** start the same script twice, in two terminals.
- **Browser:** open the page in two tabs or two windows. A tab in the background is throttled by the browser, so keep both visible while testing.
- **One process:** create two clients with `createRealtimeClient()` in one script. The manual's samples do this with `clientA` and `clientB`.
- A message sent with the default `receivers: 'others'` does not come back to the sender. With a single client, use `receivers: 'all'` to see an event arrive.
- `client.stats` has the round-trip time, and `client.vitalStatsToString(true)` gives a text dump for a bug report. See [`manual/statistics.md`](docs/manual/statistics.md).
- The SDK writes its log lines to the console with the prefix `[RealtimeCore]`. There is nothing to enable. See [`manual/logging.md`](docs/manual/logging.md).

## Samples

The manual has two complete programs and no sample project to download:

| Sample | Manual page |
|---|---|
| Connect, join, send a ping, receive it | [`getting-started/quick-start-guide.md`](docs/getting-started/quick-start-guide.md) |
| Connect, join, ping, leave, disconnect, dispose | [`bindings/javascript-typescript-api.md`](docs/bindings/javascript-typescript-api.md), "Full Example" |
