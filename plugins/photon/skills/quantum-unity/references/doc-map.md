# Quantum 3 manual map

Source: the documentation package bundled with Quantum 3.1.0 Stable, build 2313. It is an export of https://doc.photonengine.com/quantum/v3/ from 2026-11-16 with 188 pages.

A copy of the whole package is in `docs/`, next to this file, with `docs/index.md` as its index and `docs/version.txt` as its version. Each path below is valid in three places:

- **In the project:** relative to the documentation folder, `Assets/Photon/Quantum/Documentation~/`, or `PackagesDocumentation/<package name>/Documentation~/` for a registry or git package. Prefer this copy when it exists, because it matches the installed SDK.
- **In this skill:** relative to `docs/`. The links in the tables open this copy. Use it when the project has no documentation folder. It needs no network access.
- **Online:** for a page newer than the packaged copy, append the path to `https://doc.photonengine.com/quantum/v3/`. With the `.md` ending the page is returned as markdown, for example https://doc.photonengine.com/quantum/v3/manual/commands.md

This map lists the pages needed most often. `docs/index.md` lists all 188 with a description each. Links inside the pages are relative, so they work in the packaged copy too. Online, the same list is https://doc.photonengine.com/llms-quantum.md.

## Start

| Topic | Path |
|---|---|
| Package index, with a description of every page | [`index.md`](docs/index.md) |
| Introduction | [`quantum-intro.md`](docs/quantum-intro.md) |
| SDK download and initial setup | [`getting-started/initial-setup.md`](docs/getting-started/initial-setup.md) |
| Create a Quantum App ID | [`reference/create-quantum-appid.md`](docs/reference/create-quantum-appid.md) |
| New features in 3.1 | [`getting-started/whats-new/whats-new-3.1.md`](docs/getting-started/whats-new/whats-new-3.1.md) |
| Release notes 3.1 | [`getting-started/release-notes/release-notes-3.1.md`](docs/getting-started/release-notes/release-notes-3.1.md) |
| Release notes 3.0 | [`getting-started/release-notes/release-notes-3.0.md`](docs/getting-started/release-notes/release-notes-3.0.md) |
| Migration from Quantum 2 to 3.0 | [`getting-started/migration-guide/migration-guide-3.0.md`](docs/getting-started/migration-guide/migration-guide-3.0.md) |
| Migration from 3.0 to 3.1 | [`getting-started/migration-guide/migration-guide-3.1.md`](docs/getting-started/migration-guide/migration-guide-3.1.md) |
| FAQ | [`getting-started/faq.md`](docs/getting-started/faq.md) |
| Glossary | [`reference/glossary.md`](docs/reference/glossary.md) |

## Tutorial

| Topic | Path |
|---|---|
| Asteroids tutorial, overview | [`tutorials/asteroids/1-overview.md`](docs/tutorials/asteroids/1-overview.md) |
| Project setup | [`tutorials/asteroids/2-project-setup.md`](docs/tutorials/asteroids/2-project-setup.md) |
| Player entity | [`tutorials/asteroids/4-player.md`](docs/tutorials/asteroids/4-player.md) |
| Player spawning | [`tutorials/asteroids/5-player-spawning.md`](docs/tutorials/asteroids/5-player-spawning.md) |
| Multiplayer | [`tutorials/asteroids/8-multiplayer.md`](docs/tutorials/asteroids/8-multiplayer.md) |
| Collision detection | [`tutorials/asteroids/10-collision-detection.md`](docs/tutorials/asteroids/10-collision-detection.md) |

## Simulation: ECS and game state

| Topic | Path |
|---|---|
| Quantum project, folders and assemblies | [`manual/quantum-project.md`](docs/manual/quantum-project.md) |
| DSL, the `.qtn` game state | [`manual/quantum-ecs/dsl.md`](docs/manual/quantum-ecs/dsl.md) |
| Components | [`manual/quantum-ecs/components.md`](docs/manual/quantum-ecs/components.md) |
| Systems | [`manual/quantum-ecs/systems.md`](docs/manual/quantum-ecs/systems.md) |
| Events and callbacks | [`manual/quantum-ecs/game-events.md`](docs/manual/quantum-ecs/game-events.md) |
| Fixed point math | [`manual/quantum-ecs/fixed-point.md`](docs/manual/quantum-ecs/fixed-point.md) |
| Frames | [`manual/frames.md`](docs/manual/frames.md) |
| Input | [`manual/input.md`](docs/manual/input.md) |
| Commands | [`manual/commands.md`](docs/manual/commands.md) |
| RNG session | [`manual/rngsession.md`](docs/manual/rngsession.md) |
| Materialization | [`manual/materialization.md`](docs/manual/materialization.md) |
| Multithreading | [`manual/multithreading.md`](docs/manual/multithreading.md) |
| Configuration files | [`manual/config-files.md`](docs/manual/config-files.md) |
| Frame timer and game timer | [`concepts-and-patterns/frame-timer.md`](docs/concepts-and-patterns/frame-timer.md) |
| Events versus polling | [`concepts-and-patterns/events-vs-polling.md`](docs/concepts-and-patterns/events-vs-polling.md) |
| Pausing | [`concepts-and-patterns/pausing.md`](docs/concepts-and-patterns/pausing.md) |

## Assets, prototypes and maps

| Topic | Path |
|---|---|
| Assets in the simulation | [`manual/assets/assets-simulation.md`](docs/manual/assets/assets-simulation.md) |
| Assets in Unity | [`manual/assets/assets-unity.md`](docs/manual/assets/assets-unity.md) |
| Extending assets for Unity | [`manual/assets/extending-assets.md`](docs/manual/assets/extending-assets.md) |
| Entity prototypes | [`manual/entity-prototypes.md`](docs/manual/entity-prototypes.md) |
| Maps overview | [`manual/maps/overview.md`](docs/manual/maps/overview.md) |
| Map baking | [`manual/maps/map-baking.md`](docs/manual/maps/map-baking.md) |
| Dynamic map | [`manual/maps/dynamic-map.md`](docs/manual/maps/dynamic-map.md) |

## View

| Topic | Path |
|---|---|
| Entity view | [`manual/entityview.md`](docs/manual/entityview.md) |
| Entity view component | [`manual/entity-view-component.md`](docs/manual/entity-view-component.md) |
| Animation | [`manual/animation.md`](docs/manual/animation.md) |
| Mispredictions and entity views | [`concepts-and-patterns/mispredictions-and-entity-views.md`](docs/concepts-and-patterns/mispredictions-and-entity-views.md) |
| Local player view | [`manual/player/local-player-view.md`](docs/manual/player/local-player-view.md) |

## Players and sessions

| Topic | Path |
|---|---|
| Players overview | [`manual/player/player.md`](docs/manual/player/player.md) |
| Input and connection flags | [`manual/player/input-flags.md`](docs/manual/player/input-flags.md) |
| Replacement bots | [`manual/player/player-replacement.md`](docs/manual/player/player-replacement.md) |
| Starting an online session | [`manual/game-session/starting-session.md`](docs/manual/game-session/starting-session.md) |
| Reconnecting | [`manual/game-session/reconnecting.md`](docs/manual/game-session/reconnecting.md) |
| Starting from a snapshot | [`manual/game-session/starting-from-snapshot.md`](docs/manual/game-session/starting-from-snapshot.md) |
| Async extensions | [`manual/game-session/async-extensions.md`](docs/manual/game-session/async-extensions.md) |
| Start UI | [`manual/game-session/start-ui.md`](docs/manual/game-session/start-ui.md) |
| Sample menu (Quantum Menu) customization | [`manual/sample-menu/sample-menu-customization.md`](docs/manual/sample-menu/sample-menu-customization.md) |
| Dashboard configuration | [`manual/game-session/dashboard-configuration.md`](docs/manual/game-session/dashboard-configuration.md) |
| Regions | [`reference/regions-quantum3.md`](docs/reference/regions-quantum3.md) |
| WebGL | [`manual/webgl.md`](docs/manual/webgl.md) |
| Consoles | [`consoles/overview.md`](docs/consoles/overview.md) |

## Physics

| Topic | Path |
|---|---|
| Physics overview | [`manual/physics/overview.md`](docs/manual/physics/overview.md) |
| Collider and body components | [`manual/physics/collider-body.md`](docs/manual/physics/collider-body.md) |
| Static colliders | [`manual/physics/statics.md`](docs/manual/physics/statics.md) |
| Callbacks | [`manual/physics/callbacks.md`](docs/manual/physics/callbacks.md) |
| Queries | [`manual/physics/queries.md`](docs/manual/physics/queries.md) |
| Joints | [`manual/physics/joints.md`](docs/manual/physics/joints.md) |
| Continuous collision detection | [`manual/physics/ccd.md`](docs/manual/physics/ccd.md) |
| Kinematic character controller | [`manual/physics/kcc.md`](docs/manual/physics/kcc.md) |
| 2.5D physics | [`manual/physics/physics-25d.md`](docs/manual/physics/physics-25d.md) |
| Settings | [`manual/physics/settings.md`](docs/manual/physics/settings.md) |
| Physics performance | [`manual/physics/physics-performance.md`](docs/manual/physics/physics-performance.md) |
| KCC addon | [`addons/kcc/overview.md`](docs/addons/kcc/overview.md) |

## Navigation and bots

| Topic | Path |
|---|---|
| Navigation overview | [`manual/navigation/overview.md`](docs/manual/navigation/overview.md) |
| Importing a Unity navmesh | [`manual/navigation/workflow-navmesh.md`](docs/manual/navigation/workflow-navmesh.md) |
| Creating navmesh agents | [`manual/navigation/workflow-agents.md`](docs/manual/navigation/workflow-agents.md) |
| Agent avoidance | [`manual/navigation/avoidance.md`](docs/manual/navigation/avoidance.md) |
| Bot SDK addon | [`addons/bot-sdk/overview.md`](docs/addons/bot-sdk/overview.md) |
| Flow Fields addon | [`addons/flow-fields/overview.md`](docs/addons/flow-fields/overview.md) |

## Testing, performance and servers

| Topic | Path |
|---|---|
| Testing, with the frame emulator | [`manual/testing.md`](docs/manual/testing.md) |
| Replays | [`manual/replay.md`](docs/manual/replay.md) |
| Multiplayer Play Mode | [`manual/mppm.md`](docs/manual/mppm.md) |
| Multi-client runner | [`concepts-and-patterns/multiclient.md`](docs/concepts-and-patterns/multiclient.md) |
| Profiling | [`manual/profiling.md`](docs/manual/profiling.md) |
| Optimizations | [`concepts-and-patterns/optimizations.md`](docs/concepts-and-patterns/optimizations.md) |
| Prediction culling | [`manual/prediction-culling.md`](docs/manual/prediction-culling.md) |
| Cheat protection | [`manual/cheat-protection.md`](docs/manual/cheat-protection.md) |
| Webhooks | [`manual/webhooks.md`](docs/manual/webhooks.md) |
| Plugin SDK, custom server | [`addons/plugin-sdk/overview.md`](docs/addons/plugin-sdk/overview.md) |
| Animator addon | [`addons/animator/overview.md`](docs/addons/animator/overview.md) |

## Game samples

The samples behind `sample-patterns.md`.

| Topic | Path |
|---|---|
| Platform Shooter 2D | [`game-samples/platform-shooter-2d/overview.md`](docs/game-samples/platform-shooter-2d/overview.md) |
| Friendslop | [`game-samples/friendslop/overview.md`](docs/game-samples/friendslop/overview.md) |
| Sports Arena Brawler | [`game-samples/sports-arena-brawler.md`](docs/game-samples/sports-arena-brawler.md) |
| Twin Stick Shooter | [`game-samples/twin-stick-shooter.md`](docs/game-samples/twin-stick-shooter.md) |

## Sections not listed above

The package also holds the other game samples (`game-samples/`), technical samples (`technical-samples/`), the remaining addon, physics and navigation pages, and transcripts of video tutorials (`video-tutorials/`). Find their pages in `docs/index.md`.

## Outside the package

| Topic | Page |
|---|---|
| Quantum 3 API reference | https://doc-api.photonengine.com/en/quantum/current/index.html |
