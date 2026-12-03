# Realtime Core 6 manual map

Source: https://doc.photonengine.com/realtime-core/v6/ as fetched 2026-12-02, for `@photonengine/realtime-core` 6.0.3. 30 pages, the ones that apply to JavaScript and TypeScript, out of 45.

A copy of these pages is in `docs/`, next to this file, with `docs/index.md` as its index and `docs/version.txt` as its version. The npm package contains no documentation, so there is no copy in the project. Each path below is valid in two places:

- **In this skill:** relative to `docs/`. The links in the tables open this copy. It needs no network access.
- **Online:** for a page newer than the packaged copy, append the path to `https://doc.photonengine.com/realtime-core/v6/`. With the `.md` ending the page is returned as markdown, for example https://doc.photonengine.com/realtime-core/v6/manual/rooms-and-players.md

The online list of all pages is https://doc.photonengine.com/llms-realtime-core.md. Links inside the pages are absolute and open the online documentation. To follow one in the packaged copy, take the part of the address after `/realtime-core/v6/` and add `.md`.

## Reading a page for JavaScript

The manual serves all bindings. Most pages show each sample three times, for C++, C and JavaScript, and many tables have one column per binding.

- Use the sample under the **JavaScript** heading and the JavaScript column of a table. Skip the C++ and C samples and do not carry their names over.
- The JavaScript samples assume a `client` that already exists, and `clientA` and `clientB` where two are needed. See "What the JavaScript Samples Assume" on the JavaScript/TypeScript API page.
- Text that names only C++ types, threads, UDP or builds does not apply.

## Start

| Topic | Path |
|---|---|
| Index of the packaged pages | [`index.md`](docs/index.md) |
| **The JavaScript and TypeScript package: install, loading the module, pump, errors, events, values, rooms, lifetime, web build differences, TypeScript, full example** | [`bindings/javascript-typescript-api.md`](docs/bindings/javascript-typescript-api.md) |
| What Realtime Core is and when to use another Photon product | [`realtime-core-intro.md`](docs/realtime-core-intro.md) |
| Quick start: App ID, client, connect, join, events, complete program | [`getting-started/quick-start-guide.md`](docs/getting-started/quick-start-guide.md) |
| Install from npm. The rest of the page is about the C++ packages | [`getting-started/sdk-download.md`](docs/getting-started/sdk-download.md) |
| Release notes of all bindings | [`getting-started/release-notes.md`](docs/getting-started/release-notes.md) |
| Support channels | [`getting-started/get-help.md`](docs/getting-started/get-help.md) |

## Client

| Topic | Path |
|---|---|
| Creating the client, the service loop, state getters | [`manual/client-and-service-loop.md`](docs/manual/client-and-service-loop.md) |
| Promises, results, chaining, pending operations | [`manual/asynchronous-operations.md`](docs/manual/asynchronous-operations.md) |
| `on`, `once`, `off`, listener options, calls from inside a handler | [`manual/callbacks-and-subscriptions.md`](docs/manual/callbacks-and-subscriptions.md) |
| Construction options, `client.config`, protocol, server time | [`manual/configuration.md`](docs/manual/configuration.md) |
| Strings. Plain strings in JavaScript | [`manual/strings.md`](docs/manual/strings.md) |

## Connection

| Topic | Path |
|---|---|
| `connect`, connection states, `disconnect`, `reconnect`, region selection | [`manual/connection-and-regions.md`](docs/manual/connection-and-regions.md) |
| User IDs, authentication providers, custom and multi-step authentication | [`manual/authentication.md`](docs/manual/authentication.md) |
| Error codes, the `error` event, disconnect causes, recovery | [`manual/errors-and-disconnects.md`](docs/manual/errors-and-disconnects.md) |
| Region codes, region allowlist | [`reference/regions.md`](docs/reference/regions.md) |

## Rooms and matchmaking

| Topic | Path |
|---|---|
| Create, join, leave, room options, the `Room` object, players, master client, rejoin, reserved slots | [`manual/rooms-and-players.md`](docs/manual/rooms-and-players.md) |
| Lobbies, room lists, random matchmaking, matchmaking modes, lobby statistics | [`manual/lobbies-and-matchmaking.md`](docs/manual/lobbies-and-matchmaking.md) |
| SQL lobbies, `C0` to `C9`, filter syntax | [`manual/sql-lobby-matchmaking.md`](docs/manual/sql-lobby-matchmaking.md) |
| Friends: `findFriends`, the cached friend list | [`manual/friends.md`](docs/manual/friends.md) |

## Events and state

| Topic | Path |
|---|---|
| `sendEvent`, send options, receivers, target players, interest groups, receiving | [`manual/events/custom-events.md`](docs/manual/events/custom-events.md) |
| Value types, containers, typed dictionaries, custom types | [`manual/events/structured-payloads.md`](docs/manual/events/structured-payloads.md) |
| The room's event cache for late joiners | [`manual/events/event-caching.md`](docs/manual/events/event-caching.md) |
| Room and player properties, change events, compare-and-swap | [`manual/custom-properties.md`](docs/manual/custom-properties.md) |
| Direct messaging. Relay only in the web build | [`manual/direct-messaging.md`](docs/manual/direct-messaging.md) |

## Diagnostics

| Topic | Path |
|---|---|
| `client.stats`, traffic statistics, `vitalStatsToString` | [`manual/statistics.md`](docs/manual/statistics.md) |
| Log levels and where log lines go. Console only in JavaScript | [`manual/logging.md`](docs/manual/logging.md) |

## Reference

| Topic | Path |
|---|---|
| Every client event with its payload | [`reference/client-callbacks.md`](docs/reference/client-callbacks.md) |
| Every enum with its JavaScript names and numbers, the error codes of each operation | [`reference/enums.md`](docs/reference/enums.md) |
| Fields of `Player`, `RoomListing`, `NetworkStats` and the other data types, the value type table | [`reference/data-types.md`](docs/reference/data-types.md) |
| Glossary of Photon terms: actor, lobby, master client, TTL | [`reference/glossary.md`](docs/reference/glossary.md) |

## Pages that are not packaged

They do not apply to the JavaScript package. Do not use them to answer a JavaScript question. Online under `https://doc.photonengine.com/realtime-core/v6/`:

| Pages | Why |
|---|---|
| `bindings/cpp-api`, `bindings/c-api`, `bindings/legacy-header` | Other language bindings |
| `voice/`, 10 pages | Voice is C++ only and is not available in the web build |
| `consoles/overview` | Console platforms |
| `gaming-circle/circle-discord` | Community |

## Outside the manual

| Topic | Address |
|---|---|
| The package on npm | https://www.npmjs.com/package/@photonengine/realtime-core |
| Photon Dashboard, App IDs | https://dashboard.photonengine.com |
| Index of all Photon documentation | https://doc.photonengine.com/llms.txt |
| Realtime pricing | https://www.photonengine.com/realtime/pricing |

There is no generated API reference for the JavaScript package. Use the manual and the type declarations in the project, see "Looking up a name" in `project-layout.md`.
