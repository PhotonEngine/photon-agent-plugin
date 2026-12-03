---
name: quantum-unity
description: "Use for Photon Quantum 3 in Unity (deterministic predict/rollback): building, starting or prototyping a new multiplayer game with Quantum, writing, reviewing or debugging simulation code, .qtn declarations, systems, input, commands, events, views and simulation tests, or tracking down a desync. Not for Photon Fusion, which belongs to fusion-unity-2 in Unity and to fusion-godot-3 in Godot. Not for choosing between Photon products, which belongs to photon-get-started."
---

# Photon Quantum 3 for Unity

Photon Quantum is a deterministic predict/rollback engine for online multiplayer games in Unity. The simulation is a pure function of player input and config assets. It runs on fixed-point math (`FP`) inside a state container called the Quantum `Frame`, and any frame can be simulated again at any time during rollback. Unity does not run the game. It renders the simulation and feeds input into it.

Every change therefore belongs to one of two sides:

- **Simulation:** deterministic gameplay code. Strict rules apply.
- **View:** Unity-side code that reads simulation state and shows it.

## Choose the topology first

Settle the product and the topology with the user before writing code for a new game. They are the most important decisions in a multiplayer project and are very hard to change later. Follow "Choose the topology first" in the `photon-get-started` skill: ask about the game, list the options with their trade-offs, check that Quantum fits, and wait for the user to confirm.

## Scope and versions

- Covers Quantum 3 in Unity. The packaged references were written for the SDK version in `references/sdk-version.md`.
- Do not generate code for Quantum 1 or Quantum 2. For a Quantum 2 project, point to the migration guide: `references/docs/getting-started/migration-guide/migration-guide-3.0.md`, online at https://doc.photonengine.com/quantum/v3/getting-started/migration-guide/migration-guide-3.0
- App ID, account, pricing and product choice belong to the `photon-get-started` skill.

## Input

- What the user wants to build, review or fix.
- Whether a Unity project with the SDK is available. Look for `Assets/Photon/Quantum/`. If a project is open and the SDK is missing, or a new project is being set up, see `references/sdk-install.md`.
- For a bug: the error or log line, whether it happens in local play or only online, and the code involved.

## Required reading

Before you create, move or restructure any file, and always when you set up a new project or game, read these files in full. This is a requirement, not a suggestion:

- `references/sample-patterns.md`: how Photon's samples structure a Quantum game. Follow it.
- `references/determinism-rules.md`: rules for simulation code. Follow it.

Depart from `sample-patterns.md` only when the user asks for it, and say where you did.

## Documentation lookup

Use the first source that applies.

1. **Project documentation.** If `Assets/Photon/Quantum/Documentation~/index.md` exists, read from there. When the SDK is installed as a registry or git package, the path is `PackagesDocumentation/<package name>/Documentation~/index.md` in the project folder. These pages match the installed SDK version. If the SDK folder exists but `Documentation~` does not, install the documentation as described in `references/project-layout.md`, or ask the user to do it in the Quantum Hub.
2. **Packaged references.** Use these when no project is open, when the project has no documentation folder, or when they cover the question:
   - `references/determinism-rules.md`: before writing or reviewing any simulation code.
   - `references/sample-patterns.md`: required before creating files, see "Required reading". Systems, configs, timers, maps and prototypes, players, views, events, input, startup and App ID.
   - `references/code-style.md`: the Photon sample C# code style. Recommended when writing or reviewing C#.
   - `references/project-layout.md`: before creating or moving files, touching config assets or looking up an API.
   - `references/common-tasks.md`: for entities, components, systems, input, commands, events, assets, views, codegen, map baking, tests and verification.
   - `references/gotchas.md`: when something compiles but does not work, or a checksum error appears.
   - `references/doc-map.md`: to find the manual page for a topic.
   - `references/docs/`: the whole Quantum 3 manual as markdown, 188 pages, from the SDK build named in `references/sdk-version.md`. Do not read it front to back. Find the page in `references/doc-map.md` or `references/docs/index.md` and read only that page.
   - `references/sdk-install.md`: when the project has no Quantum SDK or a new project is being set up. It has the download link and the import steps.
   - `references/sdk-version.md`: to compare the project's SDK version with the one these files were written for.
3. **Online documentation.** Use it when the packaged manual does not cover the question, or when the project's SDK is newer than the packaged manual. Find the page in `references/doc-map.md` or in https://doc.photonengine.com/llms-quantum.md and read its markdown version by appending `.md` to the page URL. The API reference is at https://doc-api.photonengine.com/en/quantum/current/index.html

Say which of the three sources your answer is based on, and name or link the manual page you used.

## Steps

1. Check for a project and the SDK. If a Unity project is open without it, or the user wants a new Quantum project, install the SDK as described in `references/sdk-install.md`. Tell the user before downloading anything.
2. Check the SDK version. Compare with `references/sdk-version.md` and tell the user if they differ.
3. Decide whether the change is simulation, view or both. Ask if it is unclear.
4. Read the files under "Required reading", then the matching reference or documentation page, before writing code.
5. Write the change:
   - Declare data in `.qtn` files first. Never edit generated C#.
   - Put simulation code under `Assets/QuantumUser/Simulation`.
   - Register every new system in the `SystemsConfig` asset.
   - Never edit files under `Assets/Photon/Quantum/`.
   - For connecting and starting a game, use the SDK's Start UI or its bundled Quantum Menu. Both need the TextMeshPro Essential Resources imported first. See `references/sample-patterns.md`, section 10.
6. Carry out the follow-up actions the change needs, or list them for the user: run the codegen, bake the map, register the system.
7. Verify as described in `references/common-tasks.md`: compile, run simulation tests, then local play mode.

## With and without a project

- **A project is open and commands can run:** use the commands in the references for codegen, documentation install and tests. Check the log for errors before assuming that generated types exist.
- **No project, for example a plain chat:** give the code with its target file path, then list the editor actions the user has to perform, by menu path. Do not say that codegen ran, that a map was baked or that code compiled or passed tests unless you ran it and saw the result.

## Output

- Code, with the target path for every file.
- An "after applying" list: codegen, `SystemsConfig` registration, map bake and tests, as far as they apply.
- The documentation source used: project docs, packaged references with the manual page, or an online page with its link.
- A version note if the project's SDK differs from `references/sdk-version.md`.

## Facts not to infer

- API names and signatures. If a type or method is not confirmed by the project's sources, the SDK's XML documentation, the references or the documentation, say that it is unconfirmed. Do not invent it.
- The project's SDK version. Read it from the project or ask.
- Whether generated types exist. That depends on the codegen having run without errors.
- That the SDK was downloaded or imported. Say so only after you did it and saw `Assets/Photon/Quantum/build_info.txt`.
- Anything about App IDs, plans or pricing.

## When to ask, stop or decline

- The request needs code that breaks a determinism rule, for example `float` math, Unity physics or `System.Random` inside the simulation: do not write it. Explain the rule and offer the deterministic alternative.
- The request means editing `Assets/Photon/Quantum/**` or any `Generated` folder: decline and explain where the change belongs instead.
- The question is about Photon Fusion: Fusion 2 in Unity is the `fusion-unity-2` skill and Fusion 3 in Godot is the `fusion-godot-3` skill. This plugin has no skill for other Fusion SDKs.
- The question is about Photon Realtime Core in a JavaScript or TypeScript project: that is the `realtime-core-js-6` skill.
- The project uses Quantum 1 or 2: do not generate code. Point to the migration guide.
