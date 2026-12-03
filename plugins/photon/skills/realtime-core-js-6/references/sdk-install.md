# Installing Photon Realtime Core for JavaScript and TypeScript

The SDK is the npm package `@photonengine/realtime-core`. There is no archive to download.

- Install command: `npm install @photonengine/realtime-core`
- Package page: https://www.npmjs.com/package/@photonengine/realtime-core

This skill was written for version 6.0.3. The package page lists the current version. If it is newer, tell the user and read the release notes, see `sdk-version.md`.

## When to use this

- A JavaScript or TypeScript project is open and `node_modules/@photonengine/realtime-core/package.json` does not exist.
- A new project is being set up for Realtime Core.

Do not use it when the package is already installed. Never change the installed version without the user's agreement. If the project's `package.json` lists `photon-realtime`, the project uses the older Photon JavaScript SDK. That is a different SDK with a different API. Say so and ask before adding Realtime Core next to it.

## Before installing

- Tell the user what you are about to install, from the npm registry, and that it is added to the project's `package.json`. The package is about 2 MB large. Most of it is the WebAssembly module.
- Continue only if the user asked for the setup or agrees.
- The SDK is licensed software under the Photon license terms, named in the package's `LICENSE.txt`. Do not copy its files into the project's source folders and do not pass them on. Keep it a dependency in `node_modules`.
- Use the project's package manager. If the project has a `pnpm-lock.yaml` or a `yarn.lock`, use pnpm or yarn with the same package name.

## 1. Install

1. Check the requirements:
   - The package is an ES module. The project must load it as one: `"type": "module"` in `package.json`, `.mjs` files, or a bundler. The manual describes no CommonJS build.
   - Node.js 22 or later, when the code runs under Node.js. Check with `node --version`.
   - In the browser: any current browser. Web Workers are supported.
2. Run `npm install @photonengine/realtime-core` in the project folder.
3. If the code runs under Node.js, also run `npm install ws`. The WebSocket transport needs it there. It is an optional peer dependency, version 8 or later, so npm does not install it by itself. A browser project does not need it.

## 2. Bundler and the `.wasm` file

The package holds the loader `realtimecore.mjs` and the module `realtimecore.wasm` next to each other in `dist/native/`. The loader finds the `.wasm` file through `import.meta.url`.

- **Vite and webpack 5:** nothing to configure. The manual names these two. The package's `README.md` names Rollup and esbuild as well.
- **Node.js without a bundler:** nothing to configure.
- **Another setup, or the file is served from elsewhere:** serve `realtimecore.wasm` yourself and pass its location on the first call, either `preloadRealtime({ url })` or the option `wasm: { url }` of `createRealtimeClient()`. The package exports the file as `@photonengine/realtime-core/realtimecore.wasm`, so an asset import such as Vite's `...realtimecore.wasm?url` gives the address. To load the bytes yourself, pass `binary` instead of `url`.
- The module loads once per page or process. Only the first location counts. A later call with a different location rejects.
- The module has no `eval` and no `new Function`, so it loads under a strict Content Security Policy.

See [`bindings/javascript-typescript-api.md`](docs/bindings/javascript-typescript-api.md), "Loading the Module".

## 3. After the install

1. Confirm that `node_modules/@photonengine/realtime-core/package.json` exists and read its `version`. Tell the user which version was installed.
2. Set the App ID. See "The App ID: works out of the box" in `project-layout.md`. Getting an App ID belongs to the `photon-get-started` skill. The app is created in the Photon Dashboard as a **Realtime** application.
3. For TypeScript, the package has its own type declarations and there is no `@types` package. Set `"skipLibCheck": true` in `tsconfig.json`, see `gotchas.md`.
4. The package contains no manual and no agent guide. Use the packaged manual in `docs/` and the type declarations in the package, see `project-layout.md`.

## New project

Create the project first, with the tools the user has: for the browser a bundler project such as Vite, for Node.js a folder with `npm init` and `"type": "module"`. Then follow steps 1 to 3. The first program to write is the full example on [`getting-started/quick-start-guide.md`](docs/getting-started/quick-start-guide.md).

## Without command access

In a plain chat, give the user the install commands and the steps under "After the install". Do not say that the package was installed unless you ran the command and saw the result.
