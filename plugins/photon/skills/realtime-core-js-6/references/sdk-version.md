# SDK version this skill was written for

| | |
|---|---|
| Product | Photon Realtime Core for JavaScript and TypeScript |
| Package | `@photonengine/realtime-core` on npm |
| Version | 6.0.3, Stable. The newest version on npm on 2026-12-02 |
| Runtimes | Browsers, Web Workers, Node.js 22 or later. ES module only |
| Packaged manual | `docs/`, 30 of the 45 pages of https://doc.photonengine.com/realtime-core/v6/ as markdown, fetched 2026-12-02. The pages that apply to JavaScript. `docs/version.txt` names the export. The newest page is dated 2026-11-18 |

## Find the project's version

- Read `version` in `node_modules/@photonengine/realtime-core/package.json`. This is the installed version.
- The project's own `package.json` and its lock file show the version range that was asked for.
- At runtime, `getVersion()` resolves to `{ native, protocol }`: the version of the native library inside the WebAssembly module and of the Photon protocol. The manual does not say how the native version relates to the npm version. Use the `package.json` for the npm version.
- Versions on npm: 6.0.0, 6.0.1, 6.0.2, 6.0.3. The release notes name 6.0.1 as the first release with the JavaScript bindings.

## What the package ships for agents

Version 6.0.3 ships no agent guide and no manual. It has a `README.md` with a short overview, the type declarations in `dist/`, `LICENSE.txt` and `THIRD_PARTY_NOTICES.txt`. The type declarations carry a comment on most members. They are the exact API of the installed version, see "Looking up a name" in `project-layout.md`. If a later version has an `AGENTS.md` or a documentation folder in the package, follow it where it differs from the packaged references.

## If the version differs

- Tell the user which version the project has and that this skill was written for 6.0.3.
- Newer version: read the online release notes, https://doc.photonengine.com/realtime-core/v6/getting-started/release-notes.md, use the online manual pages instead of the packaged ones, and confirm every name in the installed type declarations.
- Older version: suggest updating. 6.0.0 predates the release note that announces the JavaScript bindings.
- Major version other than 6: stop and say that this skill covers version 6 only.

## Release notes that concern JavaScript

From [`getting-started/release-notes.md`](docs/getting-started/release-notes.md). The page covers all bindings and does not mark which entries reach the npm package.

| Version | Build | Entries |
|---|---|---|
| 6.0.3 | 763, 2026-12-01 | Fixes in custom authentication: it no longer stops when the provider returns data with a successful result, and the authentication values are sent when no user ID is set. Fixes in dictionary serialization. The region selection mode and the protocol can be changed while disconnected, which is described for C++ only |
| 6.0.2 | 635, 2026-11-10 | Nothing for JavaScript |
| 6.0.1 | 545, 2026-10-28 | JavaScript and TypeScript bindings added |

## Differences between the manual and the package

Found by comparing the manual with the type declarations of 6.0.3. Where they differ, the type declarations are right for the installed version.

- `joinOrCreateRoom(name, createOptions?, joinOptions?)` takes join options as a third argument.
- `changeGroups(remove, add)`: the declaration gives the range of an interest group as 1 to 255. Group 0 is always received.
- `playerTtlMs: -1` keeps an inactive player forever, according to the declaration and the glossary.
- The package also exports the `*Values` tables, such as `ErrorCodes`, `DisconnectCauseValues`, `LobbyTypeValues` and `EventCacheValues`. They map each name to its number. Code uses the string names.
- `LogLevelValues` and the type `LogLevel` are exported, but no function takes them. There is no logging API in JavaScript.
- The subpath `@photonengine/realtime-core/integration` is not in the manual. Its declaration says it is for a package that embeds the Realtime module in its own WebAssembly build. Do not use it in a game or app.
- `ConnectOptions.tryUseDatagramEncryption` exists but concerns UDP, which the web build does not have.
- With `"skipLibCheck": false`, `tsc` reports 13 errors inside the package's own declaration files, in `dist/RealtimeClient.d.ts` and `dist/native/NativeModule.d.ts`. They refer to internal types that are not shipped. A project needs `"skipLibCheck": true`. Do not edit the package to fix them.
- The package's `README.md` has a typing mistake in its list of value helpers, `string['a']`. There is no such helper. The helpers are listed in `api-overview.md`.

## Not in the manual

Do not state these from memory. Say that the manual does not give them:

- Addresses of the name server or of master servers.
- The limit of concurrent users, of messages per second in a room, of the size of the event cache, and of the size of one event. The first two are shown in the Photon Dashboard.
- Webhooks and WebRPC. Rooms can name server plugins with the option `plugins`.
- A guide for moving from the older `photon-realtime` SDK.
- A generated API reference for JavaScript.

## Online documentation paths

- The manual is under `https://doc.photonengine.com/realtime-core/v6/`. `/realtime-core/current/` leads to the newest version.
- Append `.md` to a page address to get markdown. The index of all pages is https://doc.photonengine.com/llms-realtime-core.md
- Pages under `/realtime/` describe Realtime 5 for C# and the older JavaScript SDK. Do not use them for Realtime Core.
