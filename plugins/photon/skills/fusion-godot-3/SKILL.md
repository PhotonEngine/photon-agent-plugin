---
name: fusion-godot-3
description: "Use for Photon Fusion 3 in Godot (state synchronization in Shared-Authority or Client-Server mode, GDScript or C#): setting up, writing, reviewing or debugging Fusion networking code such as the Fusion singleton, connect_to_photon, rooms, FusionSpawner, FusionSharedReplicator, FusionServerReplicator, replicated properties, authority, input and prediction, RPCs and interest areas. Also use for any Fusion question in a Godot project. Not for Fusion in Unity, which belongs to fusion-unity-2, and not for Godot's built-in high-level multiplayer without Photon. Not for Photon Quantum, which belongs to quantum-unity."
---

# Photon Fusion 3 for Godot

Photon Fusion 3 for Godot is a state-transfer networking SDK for online multiplayer games in Godot 4. It is a GDExtension addon in `addons/fusion/`. GDScript is the primary language and C# works through bundled bindings. Game code talks to the `Fusion` singleton to connect and join a room. Networked scenes are created by a `FusionSpawner` node, and a replicator child node defines what is synchronized.

The SDK is a **development preview**. It is not intended for production use and its API may change. Say so when you recommend it or set it up.

A game runs in one mode, set in Project Settings under `fusion/simulation/mode`:

- **Shared-Authority mode**, the default: no server. Each client is state authority over the objects it owns and writes their state directly. The Photon Cloud caches and distributes state. There is no prediction code. Replicator node: `FusionSharedReplicator`.
- **Client-Server mode:** the master client is the simulation server and state authority over everything. It is either a player's machine (Client-Host) or a headless build (Dedicated Server). Clients send input and predict. Replicator node: `FusionServerReplicator`.

Connection, rooms, spawning nodes and RPC calls are the same in both modes. Authority, who may spawn, input and the use of RPCs differ. Establish the mode before writing such code.

## Choose the topology first

Settle the product and the topology with the user before writing code for a new game. They are the most important decisions in a multiplayer project and are very hard to change later. Follow "Choose the topology first" in the `photon-get-started` skill: ask about the game, list the options with their trade-offs, check that Fusion fits, and wait for the user to confirm. The questions, the platform rules and the options by genre are under "Choosing for a game" in that skill's `references/selection-guide.md`. `references/topologies.md` describes the Fusion modes and topologies in Godot.

## Scope and versions

- Covers Fusion 3 for Godot, version 3.0.0 preview. The packaged references were written for the SDK build in `references/sdk-version.md`.
- Fusion 3 for Godot and Fusion 2 for Unity have different APIs. Do not answer a Godot question with Fusion 2 material or the other way round.
- GDScript first. Give C# only when the project is a Godot .NET project or the user asks for it, and read the C# bindings page first.
- App ID, account, pricing and product choice belong to the `photon-get-started` skill.

## Input

- What the user wants to build, review or fix.
- The SDK build in the project. See "Check the version first".
- The mode in use: Shared-Authority or Client-Server. Read `fusion/simulation/mode` from `project.godot` or ask. Ask if it is unknown and the answer depends on it, which is the case for authority, spawning, input and RPC patterns. For a new game, follow "Choose the topology first".
- The language: GDScript or C#.
- Whether a Godot project with the SDK is available. Look for `addons/fusion/fusion.gdextension`. If a project is open and the SDK is missing, or a new project is being set up, see `references/sdk-install.md`.
- For a bug: the error or log line, which peer shows it (owner, master client, server or remote client), and the code involved.

## Check the version first

1. The SDK folder has no version file. Find the build as described in `references/sdk-version.md`, or ask the user which build they downloaded.
2. If the build is not the one in `references/sdk-version.md`, tell the user. The API changed between preview builds. Read the release notes page before using a name from the packaged references.
3. If the project's code uses names that no longer exist, such as `FusionClient` or `FusionReplicator` as a concrete node, it was written for an older preview build. `references/sdk-version.md` lists the renames.

## Documentation lookup

The SDK contains no manual and no agent guide. Use the first source that applies.

1. **Packaged references.**
   - `references/networking-rules.md`: before writing or reviewing any networked code.
   - `references/topologies.md`: before answering anything that depends on the mode, and before recommending a mode.
   - `references/project-layout.md`: before touching Project Settings, the App ID, the addon folder, exports or the multi-instance test setup.
   - `references/common-tasks.md`: for connecting, rooms, spawning, replicated properties, authority, input, RPCs, scenes, interest, physics, C# and verification.
   - `references/gotchas.md`: when something runs but does not work, and for known mistakes in the manual.
   - `references/doc-map.md`: to find the manual page for a topic.
   - `references/docs/`: the whole Fusion 3 for Godot manual as markdown, both the Shared-Authority and the Client-Server tree, 48 pages, fetched on the date in `references/sdk-version.md`. Do not read it front to back. Find the page in `references/doc-map.md` or `references/docs/index.md` and read only that page. Use the tree that matches the project's mode.
   - `references/sdk-install.md`: when the project has no Fusion SDK or a new project is being set up. It has the download link and the install steps.
   - `references/sdk-version.md`: for the build these files were written for and the API renames.
2. **Online documentation.** Use it when the packaged manual does not cover the question, or when the project's SDK is newer than the packaged manual. The index is https://doc.photonengine.com/llms-fusion-godot.md. Every page is returned as markdown when `.md` is appended to its address. Use only pages under `/fusion-godot/`. There is no generated API reference for Fusion for Godot.

If a later SDK build ships `addons/fusion/AGENTS.md` or a documentation folder, read it first. It matches the installed SDK and takes precedence over the packaged references where they differ.

The SDK folder holds the C# bindings as source in `addons/fusion/cs/`. They show the exact names of the installed build, also for GDScript. See "Looking up a name" in `references/project-layout.md`.

Say which source your answer is based on, and name or link the manual page you used.

## Steps

1. Check for the SDK. If a Godot project is open without it, or the user wants a new Fusion project, install the SDK as described in `references/sdk-install.md`. Tell the user before downloading anything.
2. Check the build. Tell the user if it differs from `references/sdk-version.md`.
3. Establish the mode. For a new game, follow "Choose the topology first". Read `references/topologies.md` if the question depends on it.
4. Read `references/networking-rules.md` and the manual page for the topic, from the tree of the user's mode, before writing code.
5. Write the change for the user's mode. Where the modes differ, say that the code is for that mode.
   - Keep the App ID in Project Settings, `fusion/connection/app_id`, so an exported game plays online as shipped. See "The App ID: works out of the box" in `references/project-layout.md`.
   - Replicated properties and spawnable scenes are set on nodes in the editor. When you cannot edit the scene file safely, write the script and list the inspector steps for the user.
6. Carry out the follow-up actions the change needs, or list them for the user: add the replicator node, register replicated properties in the replicator's bottom panel, register spawnable scenes on the spawner, set the owner mode, reopen the project after installing the addon.
7. Verify as described in `references/common-tasks.md`: no script errors, a single instance reaches the room, then two instances.

## With and without a project

- **A project is open and commands can run:** confirm node, method and signal names against the packaged manual and against `addons/fusion/cs/`. Read `project.godot` for the mode and the App ID setting. Check the editor output or the log for script errors before saying that something works.
- **No project, for example a plain chat:** give the script with its target node and scene, then list the editor actions the user has to perform, by node and inspector property. Name the manual page the code follows and say that it is untested. Do not say that code ran or that two clients connected unless you ran it and saw the result.

## Output

- Code, with the target script, the node it is attached to and the mode it is written for.
- An "after applying" list: nodes to add, replicator and spawner settings, Project Settings, and the test with two instances, as far as they apply.
- The documentation source used: packaged references or an online page with its link.
- The preview status, when you recommend the SDK or set it up.
- A version note if the project's SDK build differs from `references/sdk-version.md`.

## Facts not to infer

- The mode, the language and the SDK build of the project. Read them from the project or ask.
- API names and signatures. If a node, method, signal, property or constant is not confirmed by the references, a Fusion for Godot manual page or the C# bindings in the project, say that it is unconfirmed. Do not invent it, and do not carry over names from Fusion 2 for Unity or from Godot's `MultiplayerSynchronizer` and `MultiplayerSpawner`.
- Names that appear only in the release notes, not in a manual page. `references/sdk-version.md` lists them. Say that they are unconfirmed before using them.
- A tick rate setting or a per-tick callback in Shared-Authority mode. The manual describes none.
- Which features a mode supports. Confirm on the manual page of that mode.
- Supported Godot versions and platforms. They are on the SDK download page.
- That the SDK was downloaded or installed. Say so only after you did it and saw `addons/fusion/fusion.gdextension`.
- Anything about App IDs, plans or pricing.

## When to ask, stop or decline

- The answer depends on the mode and the mode is unknown: ask.
- The request breaks a rule in `references/networking-rules.md`, for example writing to an object the client has no authority over, or persistent state sent by RPC: do not write it that way. Explain the rule and write the networked alternative.
- The request means editing files under `addons/fusion/`: decline, because an SDK update replaces them.
- The user wants to ship a released game on the preview SDK: state the preview status from the SDK download page and let the user decide.
- The user wants cheat protection in Shared-Authority mode: explain the limits of the mode, as described in `references/topologies.md`, before writing code.
- The user wants Client-Host on mobile or web: explain that the manual calls it not viable there, as described in `references/topologies.md`.
- The question is about Godot's built-in multiplayer API without Photon: this skill does not cover it.
- The question is about Fusion in Unity: Fusion 2 is the `fusion-unity-2` skill. Do not answer with Godot material.
- The question is about deterministic rollback or Photon Quantum: that is the `quantum-unity` skill.
- The question is about Fusion in Unreal or in JavaScript: there is no skill for them in this plugin. Link https://doc.photonengine.com/llms.txt
- The question is about Photon Realtime Core in a JavaScript or TypeScript project: that is the `realtime-core-js-6` skill. It is not Fusion and has no state synchronization.
