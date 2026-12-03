---
name: fusion-unity-2
description: "Use for Photon Fusion 2 in Unity (state synchronization with Shared, Host or Server mode): setting up, writing, reviewing or debugging Fusion 2 networking code such as NetworkRunner, NetworkObject, NetworkBehaviour, [Networked] properties, FixedUpdateNetwork, RPCs, spawning, input and the weaver. Also use for a Fusion question in Unity that does not state the version. Not for Fusion 3 in Unity and not for Fusion in JavaScript or TypeScript. Not for Fusion in Godot, which belongs to fusion-godot-3. Not for Photon Quantum, which belongs to quantum-unity."
---

# Photon Fusion 2 for Unity

Photon Fusion 2 is a state-transfer networking SDK for online multiplayer games in Unity. Networked state lives in `[Networked]` properties on `NetworkBehaviour`s. A state authority owns it and it is replicated to everyone else. Gameplay runs in fixed ticks in `FixedUpdateNetwork()`.

A game runs in one mode, chosen by `GameMode` in `NetworkRunner.StartGame()`:

- **Shared Mode:** no host. Every client is state authority over its own objects and the Photon Cloud relays state. There is no resimulation.
- **Host Mode and Server Mode:** one peer, a player's machine or a dedicated server, is state authority over everything. Clients send input and predict. They resimulate ticks when server state arrives, so tick code can run several times for the same tick.
- **Single:** offline, one local peer.

The correct pattern for authority, input and spawning differs between Shared Mode and Host or Server Mode. Establish the mode before writing such code.

## Choose the topology first

Settle the product and the topology with the user before writing code for a new game. They are the most important decisions in a multiplayer project and are very hard to change later. Follow "Choose the topology first" in the `photon-get-started` skill: ask about the game, list the options with their trade-offs, check that Fusion fits, and wait for the user to confirm. The questions, the platform rules and the options by genre are under "Choosing for a game" in that skill's `references/selection-guide.md`. `references/topologies.md` describes the Fusion modes.

## Scope and versions

- Covers Fusion 2.0 and 2.1 in Unity. The packaged references were written for the SDK version in `references/sdk-version.md`.
- Fusion 2 and Fusion 3 are different generations with different APIs. This skill does not cover Fusion 3.
- Do not generate code for Fusion 1. Point to the migration page in `references/doc-map.md`.
- App ID, account, pricing and product choice belong to the `photon-get-started` skill.

## Input

- What the user wants to build, review or fix.
- The Fusion version in the project. See "Check the version first".
- The mode in use: Shared, Host or Server. Ask if it is unknown and the answer depends on it, which is the case for authority, input, physics and spawning. For a new game, follow "Choose the topology first".
- Whether a Unity project with the SDK is available. Look for `Assets/Photon/Fusion/`. If a project is open and the SDK is missing, or a new project is being set up, see `references/sdk-install.md`.
- For a bug: the error or log line, which peer shows it (host, server or client), and the code involved.

## Check the version first

1. If a project is open, read the version as described in `references/sdk-version.md`.
2. If no project is open and the user did not state the version, ask whether they use Fusion 2 or Fusion 3.
3. Major version 3: stop using this skill. This plugin has no skill for Fusion 3. Say so and give the documentation index https://doc.photonengine.com/llms.txt. Do not answer a Fusion 3 question with Fusion 2 material.
4. Major version 1: do not generate code. Point to the migration page.
5. If the user has not chosen a version yet, say that Fusion 2 is the Unity SDK in Photon's public documentation, give the date from `references/sdk-version.md`, and continue with Fusion 2.

## Documentation lookup

Use the first source that applies.

1. **Project documentation.** If `Assets/Photon/Fusion/Documentation~/index.md` exists, read from there. When the SDK is a registry or git package, the path is `PackagesDocumentation/<package name>/Documentation~/index.md` in the project folder. These pages match the installed SDK. If the SDK folder holds `FusionDocumentation.zip` but `Documentation~` is missing, install the documentation as described in `references/project-layout.md`, or ask the user to do it in the Fusion Hub. If the project has `Assets/Photon/Fusion/AGENTS.md`, read it as well. It is the guide of the installed SDK and takes precedence over the packaged references where they differ.
2. **Packaged references.** Use these when no project is open, when the project has no documentation folder, or when they cover the question:
   - `references/networking-rules.md`: before writing or reviewing any networked code.
   - `references/topologies.md`: before answering anything that depends on the mode, and before recommending a mode.
   - `references/project-layout.md`: before touching config assets, adding an assembly definition, running the weaver or looking up an API.
   - `references/common-tasks.md`: for sessions, prefabs, scene objects, players, input, RPCs, movement, hit detection and verification.
   - `references/gotchas.md`: when something compiles but does not work.
   - `references/doc-map.md`: to find the manual page for a topic.
   - `references/docs/`: the whole Fusion 2 manual as markdown, 280 pages, from the SDK build named in `references/sdk-version.md`. Do not read it front to back. Find the page in `references/doc-map.md` or `references/docs/index.md` and read only that page.
   - `references/sdk-install.md`: when the project has no Fusion SDK or a new project is being set up. It has the download link and the import steps.
   - `references/sdk-version.md`: to read the project's version and compare it with the one these files were written for.
3. **Online documentation.** Use it when the packaged manual does not cover the question, or when the project's SDK is newer than the packaged manual. Open the page named in `references/doc-map.md`, or find it in https://doc.photonengine.com/llms-fusion.md. Use only pages under `/fusion/v2/`. The API reference is at https://doc-api.photonengine.com/en/fusion/v2/index.html

Say which of the three sources your answer is based on, and name or link the manual page you used.

## Steps

1. Check for the SDK. If a Unity project is open without it, or the user wants a new Fusion project, install the SDK as described in `references/sdk-install.md`. Tell the user before downloading anything.
2. Check the version. Tell the user if it differs from `references/sdk-version.md`.
3. Establish the mode. For a new game, follow "Choose the topology first". Read `references/topologies.md` if the question depends on it.
4. Read `references/networking-rules.md` and the manual page for the topic before writing code.
5. Write the change for the user's mode. Where the modes differ, say that the code is for that mode.
   - For connecting and starting a game, use the SDK's `FusionBootstrap` or its bundled Fusion Menu, never a menu of your own. See "Menu and connection UI" in `references/common-tasks.md`.
   - Keep the App ID in the `PhotonAppSettings` asset, so a delivered build plays online as shipped. See "The App ID: works out of the box" in `references/project-layout.md`.
6. Carry out the follow-up actions the change needs, or list them for the user: let Unity recompile and weave, add a new assembly to the weaver list, rebuild the prefab table, bake scene objects. `references/project-layout.md` has the commands and menu paths.
7. Verify as described in `references/common-tasks.md`: compile and weave, tests, local play mode, then several peers.

## With and without a project

- **A project is open and commands can run:** confirm type and member names against the project before using them. Use the commands in the references for the weaver, the documentation install and the menu actions. Check the console or log for compile and weaver errors before assuming that networked properties work.
- **No project, for example a plain chat:** give the code with its target file, then list the editor actions the user has to perform, by menu path. Name the manual page the code follows and say that it is untested. Do not say that the weaver ran or that code compiled or passed tests unless you ran it and saw the result.

## Output

- Code, with the target file for each part and the mode it is written for.
- An "after applying" list: weaving, weaver assembly list, prefab table, scene bake and tests, as far as they apply.
- The documentation source used: project docs, packaged references or an online page with its link.
- A version note if the project's SDK differs from `references/sdk-version.md`.

## Facts not to infer

- The Fusion version, the mode and the SDK build of the project. Read them from the project or ask.
- API names and signatures. If a type or member is not confirmed by the project's sources, the SDK's XML documentation, the references or a Fusion 2 manual page, say that it is unconfirmed. Do not invent it.
- Which features a mode supports. Features such as lag compensation, prediction and host migration depend on the mode. Confirm on the manual page.
- Supported Unity versions and platforms. They are listed on the SDK download page.
- That the SDK was downloaded or imported. Say so only after you did it and saw `Assets/Photon/Fusion/build_info.txt`.
- Anything about App IDs, plans or pricing.

## When to ask, stop or decline

- The Fusion version is unknown and no project is open: ask.
- The answer depends on the mode and the mode is unknown: ask.
- The request breaks a rule in `references/networking-rules.md`, for example `Instantiate` on a prefab with a `NetworkObject`, or persistent state sent by RPC: do not write it that way. Explain the rule and write the networked alternative.
- The request means editing files under `Assets/Photon/Fusion/`: decline, because an SDK upgrade overwrites them. `NetworkProjectConfig` and `PhotonAppSettings` are the exception. They are the project's settings.
- The user wants Host or Server mode in a WebGL build: explain that these modes are disabled by default there and advised against, as described in `references/topologies.md`.
- The user wants cheat protection in Shared Mode: explain the limits of Shared Mode before writing code.
- The project uses Fusion 3, or the question is about Fusion in a JavaScript or TypeScript project: this plugin has no skill for it. Say so, give the documentation index https://doc.photonengine.com/llms.txt, and do not answer with Fusion 2 material.
- The question is about deterministic rollback or Photon Quantum: that is the `quantum-unity` skill.
- The question is about Fusion in Godot: that is the `fusion-godot-3` skill. Do not answer with Fusion 2 material.
- The question is about Fusion in Unreal: there is no skill for it in this plugin. Link https://doc.photonengine.com/llms.txt
- The question is about Photon Realtime Core in a JavaScript or TypeScript project: that is the `realtime-core-js-6` skill. It is not Fusion and has no state synchronization.
