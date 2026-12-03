# Fusion 3 for Godot manual map

Source: https://doc.photonengine.com/fusion-godot/ as fetched 2026-12-02, for 3.0.0 preview build 684. 48 pages in two trees.

A copy of all pages is in `docs/`, next to this file, with `docs/index.md` as its index and `docs/version.txt` as its version. The SDK contains no documentation, so there is no copy in the project. Each path below is valid in two places:

- **In this skill:** relative to `docs/v3-shared-authority/` or `docs/v3-client-server/`. The links in the tables open this copy. It needs no network access.
- **Online:** for a page newer than the packaged copy, append the path to `https://doc.photonengine.com/fusion-godot/v3-shared-authority/` or `https://doc.photonengine.com/fusion-godot/v3-client-server/`. With the `.md` ending the page is returned as markdown, for example https://doc.photonengine.com/fusion-godot/v3-shared-authority/manual/spawning.md

The online list of all pages is https://doc.photonengine.com/llms-fusion-godot.md. Links inside the pages are absolute and open the online documentation. To follow one in the packaged copy, take the part of the address after `/fusion-godot/` and add `.md`.

## Which tree

Use the tree of the project's mode. `SA` is `docs/v3-shared-authority/`, `CS` is `docs/v3-client-server/`.

| Pages | Trees |
|---|---|
| Connection, Interest Area, Physics Replication, Large Scenes, Release Notes, Get Help, Consoles, Reference | Identical in both. The links below open the SA copy |
| Introduction, Choose Topology, SDK & Download | The same except for links |
| Quick Start Guide, Syncing Properties, Spawning, RPC Basics, RPC Example Uses, C# Bindings | Differ. Read the one of the project's mode |
| Ownership Modes, Game Samples | SA only |
| Prediction And Input | CS only |

## Start

| Topic | Path |
|---|---|
| Index of all pages | [`index.md`](docs/index.md) |
| Introduction | [`fusion-intro.md`](docs/v3-shared-authority/fusion-intro.md) |
| SDK download, Godot versions, platforms, SDK contents | [`getting-started/sdk-download.md`](docs/v3-shared-authority/getting-started/sdk-download.md) |
| Modes and topologies | [`getting-started/choose-topology.md`](docs/v3-shared-authority/getting-started/choose-topology.md) |
| Quick start, Shared-Authority: App ID, install, connect, spawn, move, properties, RPC | [SA `getting-started/quick-start-guide.md`](docs/v3-shared-authority/getting-started/quick-start-guide.md) |
| Quick start, Client-Server: mode setting, spawn request, input, prediction, complete scripts | [CS `getting-started/quick-start-guide.md`](docs/v3-client-server/getting-started/quick-start-guide.md) |
| Release notes, breaking changes and renames per build | [`getting-started/release-notes.md`](docs/v3-shared-authority/getting-started/release-notes.md) |
| Support channels | [`getting-started/get-help.md`](docs/v3-shared-authority/getting-started/get-help.md) |

## Connection and rooms

| Topic | Path |
|---|---|
| App ID, `connect_to_photon`, rooms, `FusionRoomOptions`, status, signals, disconnect, singleplayer room | [`manual/connection.md`](docs/v3-shared-authority/manual/connection.md) |
| Regions | [`reference/regions.md`](docs/v3-shared-authority/reference/regions.md) |

## Objects and state

| Topic | Path |
|---|---|
| `FusionSpawner`, spawnable scenes, sub-objects | [SA `manual/spawning.md`](docs/v3-shared-authority/manual/spawning.md) |
| The same, with despawning when a player leaves | [CS `manual/spawning.md`](docs/v3-client-server/manual/spawning.md) |
| Replicator, root replication, smoothing, custom properties, types, arrays, classes, compression, interpolation, signals, `reset_state()` | [SA `manual/replication/syncing-properties.md`](docs/v3-shared-authority/manual/replication/syncing-properties.md), [CS](docs/v3-client-server/manual/replication/syncing-properties.md) |
| Owner modes, `want_authority`, authority signals. Shared-Authority | [SA `manual/replication/ownership-modes.md`](docs/v3-shared-authority/manual/replication/ownership-modes.md) |
| `FusionServerReplicator`, input authority, input queue, prediction reset. Client-Server | [CS `manual/replication/prediction-and-input.md`](docs/v3-client-server/manual/replication/prediction-and-input.md) |
| Rigid bodies, forecast, correction tuning | [`manual/physics-replication.md`](docs/v3-shared-authority/manual/physics-replication.md) |
| `FusionInterestArea`, interest keys | [`manual/interest-area.md`](docs/v3-shared-authority/manual/interest-area.md) |
| Scene objects, `load_scene`, load modes | [`manual/large-scenes.md`](docs/v3-shared-authority/manual/large-scenes.md) |

## RPCs

| Topic | Path |
|---|---|
| `rpc`, `rpc_to`, `rpc_to_player`, targets, object and broadcast RPCs, `@rpc`, argument types | [SA `manual/rpcs/basics.md`](docs/v3-shared-authority/manual/rpcs/basics.md), [CS](docs/v3-client-server/manual/rpcs/basics.md) |
| Patterns: damage to the owner, requests to the master client | [SA `manual/rpcs/example-uses.md`](docs/v3-shared-authority/manual/rpcs/example-uses.md) |
| Patterns: requests to the server, notifications from the server | [CS `manual/rpcs/example-uses.md`](docs/v3-client-server/manual/rpcs/example-uses.md) |

## C#

| Topic | Path |
|---|---|
| Bindings, `AsFusion<T>()`, events, RPC attribute, complete scripts | [SA `manual/csharp-bindings.md`](docs/v3-shared-authority/manual/csharp-bindings.md), [CS](docs/v3-client-server/manual/csharp-bindings.md) |

## Samples, Shared-Authority only

| Topic | Path |
|---|---|
| Fusion Starter, overview and download | [`game-samples/fusion-starter/overview.md`](docs/v3-shared-authority/game-samples/fusion-starter/overview.md) |
| Fusion Starter, running it | [`game-samples/fusion-starter/getting-started.md`](docs/v3-shared-authority/game-samples/fusion-starter/getting-started.md) |
| Fusion Starter, how its code is organised | [`game-samples/fusion-starter/project-architecture.md`](docs/v3-shared-authority/game-samples/fusion-starter/project-architecture.md) |
| Racing Starter Kit | [`game-samples/racing-starter-kit.md`](docs/v3-shared-authority/game-samples/racing-starter-kit.md) |

## Reference

| Topic | Path |
|---|---|
| Glossary | [`reference/glossary.md`](docs/v3-shared-authority/reference/glossary.md) |
| Consoles | [`consoles/overview.md`](docs/v3-shared-authority/consoles/overview.md) |
| Application analytics | [`reference/counter-analytics.md`](docs/v3-shared-authority/reference/counter-analytics.md) |
| Open source software | [`reference/open-source-software.md`](docs/v3-shared-authority/reference/open-source-software.md) |
| Photon Circle Discord | [`gaming-circle/circle-discord.md`](docs/v3-shared-authority/gaming-circle/circle-discord.md) |

## Outside the manual

| Topic | Address |
|---|---|
| Photon Dashboard, App IDs | https://dashboard.photonengine.com |
| Index of all Photon documentation | https://doc.photonengine.com/llms.txt |
| Fusion pricing | https://www.photonengine.com/fusion/pricing |

There is no generated API reference for Fusion for Godot. Use the manual, the editor's class reference and `addons/fusion/cs/`.
