---
name: realtime-core-js-6
description: "Use for Photon Realtime Core 6 in JavaScript or TypeScript (the npm package @photonengine/realtime-core, for browsers, Web Workers and Node.js): setting up, writing, reviewing or debugging code that uses createRealtimeClient, connect, regions, lobbies, rooms and matchmaking, sendEvent and onEvent, custom room and player properties, authentication, reconnect and the service pump. Also use for a Photon Realtime question in a JavaScript or TypeScript project. Not for Realtime Core in C++ or C, not for Realtime 5 in C# or Unity, and not for the older photon-realtime JavaScript SDK. Not for Photon Fusion, which belongs to fusion-unity-2 and fusion-godot-3, and not for Photon Quantum, which belongs to quantum-unity."
---

# Photon Realtime Core 6 for JavaScript and TypeScript

Photon Realtime Core is Photon's base layer for matchmaking and message transport. A client connects to the Photon Cloud, is matched into a room with other players, and exchanges events and custom properties with them. For JavaScript and TypeScript it is the npm package `@photonengine/realtime-core`: the native client compiled to WebAssembly behind a TypeScript API with promises, typed events and plain values. It runs in browsers, in Web Workers and in Node.js 22 or later.

Realtime Core does not synchronize game objects and runs no game logic on a server. There is no state replication, no prediction and no authority. The master client is one of the players, not a trusted server. What is sent, when, and who decides is the game's own code.

The web build differs from the native SDK:

- **Transport:** WebSocket only, `wss` or `ws`. No UDP and no TCP.
- **Regions:** no best-region selection by ping. The name server picks the region, or the code selects one.
- **Direct messaging:** no peer-to-peer connections. Direct messages go through the server.
- **Voice:** not available.
- **Threads:** one. A timer, the pump, drives the client.

## Choose the product first

Settle the product with the user before writing code for a new game. It is the most important decision in a multiplayer project and is very hard to change later. Follow "Choose the topology first" in the `photon-get-started` skill: ask about the game, list the options with their trade-offs, and wait for the user to confirm.

Photon recommends its higher-level SDKs for most games, because they synchronize state: Fusion and Quantum. Realtime Core fits when the project needs only matchmaking and messages, such as a turn-based or lightweight game, or when it brings its own synchronization. A JavaScript or TypeScript project has no Fusion or Quantum skill in this plugin. Say what Realtime Core leaves to the game's code before the user commits to it.

## Scope and versions

- Covers `@photonengine/realtime-core` version 6. The packaged references were written for the version in `references/sdk-version.md`.
- The older Photon JavaScript SDK, the npm package `photon-realtime` with `LoadBalancingClient`, is a different SDK with a different API. Do not answer a Realtime Core question with its names or the other way round.
- The manual serves the C++, C and JavaScript bindings together. Use only the JavaScript samples and names.
- TypeScript first. Give plain JavaScript when the project is JavaScript. The same code works in both.
- App ID, account, pricing and product choice belong to the `photon-get-started` skill.

## Input

- What the user wants to build, review or fix.
- The package version in the project. See "Check the version first".
- The runtime: browser with a bundler, Web Worker, or Node.js. It decides the install steps and how to test.
- The language: TypeScript or JavaScript.
- Whether a project with the package is available. Look for `node_modules/@photonengine/realtime-core/package.json`. If a project is open and the package is missing, or a new project is being set up, see `references/sdk-install.md`.
- For a bug: the `code` of the `RealtimeError` or the `cause` of the `disconnected` event, which client shows it, and the code involved.

## Check the version first

1. Read `version` in `node_modules/@photonengine/realtime-core/package.json`.
2. If it is not the version in `references/sdk-version.md`, tell the user. For a newer version, read the release notes page and confirm names in the installed type declarations before using them.
3. If the project's `package.json` lists `photon-realtime`, or the code uses `LoadBalancingClient`, the project uses the older SDK. Stop using this skill for that code and say so. See "When to ask, stop or decline".

## Documentation lookup

The package contains no manual and no agent guide. Use the first source that applies.

1. **Packaged references.**
   - `references/client-rules.md`: before writing or reviewing any code that uses the client.
   - `references/api-overview.md`: for the names of methods, options, events, values, error codes and disconnect causes.
   - `references/common-tasks.md`: for connecting, regions, matchmaking, events, properties, reconnecting, authentication and verification, with snippets.
   - `references/project-layout.md`: before touching the App ID, the place of the client in the project, or the test with several clients. It also says where each type declaration is.
   - `references/gotchas.md`: when something runs but does not work, and for mistakes to avoid.
   - `references/doc-map.md`: to find the manual page for a topic.
   - `references/docs/`: the Realtime Core 6 manual as markdown, the 30 pages that apply to JavaScript, fetched on the date in `references/sdk-version.md`. Do not read it front to back. Find the page in `references/doc-map.md` or `references/docs/index.md` and read only that page.
   - `references/sdk-install.md`: when the project has no Realtime Core package or a new project is being set up. It has the install command and the steps for bundlers.
   - `references/sdk-version.md`: for the version these files were written for, the differences between the manual and the package, and what the manual does not state.
2. **Online documentation.** Use it when the packaged manual does not cover the question, or when the project's package is newer than the packaged manual. The index is https://doc.photonengine.com/llms-realtime-core.md. Every page is returned as markdown when `.md` is appended to its address. Use only pages under `/realtime-core/v6/`. There is no generated API reference for the JavaScript package.

If a later version of the package ships an `AGENTS.md` or a documentation folder, read it first. It matches the installed package and takes precedence over the packaged references where they differ.

The package holds its type declarations in `node_modules/@photonengine/realtime-core/dist/`. They show the exact names of the installed version and take precedence over the references and the manual where they differ. See "Looking up a name" in `references/project-layout.md`.

Say which source your answer is based on, and name or link the manual page you used.

## Steps

1. Check for the package. If a project is open without it, or the user wants a new Realtime Core project, install it as described in `references/sdk-install.md`. Tell the user before installing anything.
2. Check the version. Tell the user if it differs from `references/sdk-version.md`.
3. Establish the runtime and the language. For a new game, follow "Choose the product first".
4. Read `references/client-rules.md` and the manual page for the topic before writing code.
5. Write the change.
   - Keep the App ID and the app version in one config module of the project, so the built or started app plays online as shipped. See "The App ID: works out of the box" in `references/project-layout.md`.
   - Subscribe to `disconnected` and handle the rejection of every operation.
   - State that late joiners need goes into properties or cached events, not into plain events.
6. Carry out the follow-up actions the change needs, or list them for the user: install `ws` for Node.js, set `"type": "module"`, set `"skipLibCheck": true` for TypeScript, serve the `.wasm` file where the bundler does not, dispose the client when the session ends.
7. Verify as described in `references/common-tasks.md`: the project builds, one client reaches a room, then two clients.

## With and without a project

- **A project is open and commands can run:** confirm method, option and event names against the type declarations in `node_modules/@photonengine/realtime-core/dist/`. In a TypeScript project run the type check. Run the program and read its output before saying that something works. A run that connects needs a valid App ID.
- **No project, for example a plain chat:** give the code with its target file and runtime, then list the steps the user has to perform: the install commands, the App ID, how to start two clients. Name the manual page the code follows and say that it is untested. Do not say that code ran or that two clients met unless you ran it and saw the result.

## Output

- Code, with the target file and the runtime it is written for.
- An "after applying" list: packages to install, settings in `package.json` or `tsconfig.json`, the App ID, and the test with two clients, as far as they apply.
- The documentation source used: packaged references, the type declarations of the project, or an online page with its link.
- What the code leaves open, when it matters: no state synchronization and no cheat protection come with Realtime Core.
- A version note if the project's package differs from `references/sdk-version.md`.

## Facts not to infer

- The runtime, the language and the package version of the project. Read them from the project or ask.
- API names and signatures. If a method, option, event, enum value or type is not confirmed by the references, a Realtime Core manual page or the type declarations in the project, say that it is unconfirmed. Do not invent it, and do not carry over names from the `photon-realtime` SDK, from Realtime for C#, from Fusion or from the C++ and C samples of the manual.
- Limits the manual does not state: concurrent users, messages per second, the size of an event, the size of the event cache. `references/sdk-version.md` lists them. Point to the Photon Dashboard and the pricing page.
- Addresses of Photon servers. The client finds them by itself.
- That a feature of the native SDK exists in the web build. Confirm on the JavaScript/TypeScript API page.
- That the package was installed. Say so only after you did it and saw `node_modules/@photonengine/realtime-core/package.json`.
- Anything about App IDs, plans or pricing.

## When to ask, stop or decline

- The answer depends on the runtime and the runtime is unknown: ask.
- The request breaks a rule in `references/client-rules.md`, for example calling `service()` inside a handler, or state for late joiners sent as a plain event: do not write it that way. Explain the rule and write the alternative.
- The request means editing files under `node_modules/@photonengine/realtime-core/`: decline, because an install replaces them.
- The user wants peer-to-peer connections, UDP, best-region selection by ping or Voice in a browser or Node.js client: explain that the web build does not have them, as described on the JavaScript/TypeScript API page, and offer what it has.
- The user expects cheat protection or a server that decides: explain that a plain room has neither, as described in `references/client-rules.md`, before writing code.
- The project uses the `photon-realtime` package: this plugin has no skill for it. Say so and give the documentation index https://doc.photonengine.com/llms.txt. Moving the project to Realtime Core is a rewrite of the networking code. Offer it only if the user asks, and say that the manual has no migration guide.
- The question is about Realtime Core in C++ or C, about Voice, or about Realtime in C# or Unity: there is no skill for them in this plugin. Link https://doc.photonengine.com/llms.txt. Do not answer with JavaScript material.
- The question is about Fusion: Fusion 2 in Unity is the `fusion-unity-2` skill and Fusion 3 in Godot is the `fusion-godot-3` skill. There is no skill for Fusion in JavaScript or TypeScript in this plugin.
- The question is about deterministic rollback or Photon Quantum: that is the `quantum-unity` skill.
- The question is about which Photon product to use, an account or an App ID: that is the `photon-get-started` skill.
