# Fusion 2 manual map

Source: the documentation package bundled with Fusion 2.1.5 Release Candidate, build 2599. It is an export of https://doc.photonengine.com/fusion/v2/ from 2026-11-25 with 280 pages.

A copy of the whole package is in `docs/`, next to this file, with `docs/index.md` as its index and `docs/version.txt` as its version. Each path below is valid in three places:

- **In the project:** relative to the documentation folder, `Assets/Photon/Fusion/Documentation~/`, or `PackagesDocumentation/<package name>/Documentation~/` for a registry or git package. Prefer this copy when it exists, because it matches the installed SDK.
- **In this skill:** relative to `docs/`. The links in the tables open this copy. Use it when the project has no documentation folder. It needs no network access.
- **Online:** for a page newer than the packaged copy, append the path to `https://doc.photonengine.com/fusion/v2/`. With the `.md` ending the page is returned as markdown, for example https://doc.photonengine.com/fusion/v2/manual/spawning.md

This map lists the pages needed most often. `docs/index.md` lists all 280 with a description each. Links inside the pages are relative, so they work in the packaged copy too. Online, the same list is https://doc.photonengine.com/llms-fusion.md. Use only pages under `/fusion/v2/`.

## Start

| Topic | Path |
|---|---|
| Package index, with a description of every page | [`index.md`](docs/index.md) |
| Introduction | [`fusion-intro.md`](docs/fusion-intro.md) |
| Choose a topology | [`fusion-choose.md`](docs/fusion-choose.md) |
| SDK download, Unity versions, platforms, updating the SDK | [`getting-started/sdk-download.md`](docs/getting-started/sdk-download.md) |
| Create a Fusion App ID | [`getting-started/appid-instructions.md`](docs/getting-started/appid-instructions.md) |
| New features in 2.1 | [`getting-started/release-notes/whats-new-2-1.md`](docs/getting-started/release-notes/whats-new-2-1.md) |
| Release notes 2.1 | [`getting-started/release-notes/release-notes-2-1.md`](docs/getting-started/release-notes/release-notes-2-1.md) |
| Release notes 2.0 | [`getting-started/release-notes/release-notes-2-0.md`](docs/getting-started/release-notes/release-notes-2-0.md) |
| Coming from PUN 2 | [`getting-started/migration/coming-from-pun2.md`](docs/getting-started/migration/coming-from-pun2.md) |
| Coming from Bolt | [`getting-started/migration/coming-from-bolt.md`](docs/getting-started/migration/coming-from-bolt.md) |
| Coming from Fusion 1 | [`getting-started/migration/coming-from-fusion-v1.md`](docs/getting-started/migration/coming-from-fusion-v1.md) |

## Tutorials

| Topic | Path |
|---|---|
| Shared Mode basics, overview | [`tutorials/shared-mode-basics/overview.md`](docs/tutorials/shared-mode-basics/overview.md) |
| Shared Mode basics, first step | [`tutorials/shared-mode-basics/1-getting-started.md`](docs/tutorials/shared-mode-basics/1-getting-started.md) |
| Host Mode basics, overview. Also covers Server Mode | [`tutorials/host-mode-basics/overview.md`](docs/tutorials/host-mode-basics/overview.md) |
| Host Mode basics, first step | [`tutorials/host-mode-basics/1-getting-started.md`](docs/tutorials/host-mode-basics/1-getting-started.md) |
| Forecast vehicle physics, overview | [`tutorials/essential-forecast-vehicle-physics/overview.md`](docs/tutorials/essential-forecast-vehicle-physics/overview.md) |

## Core objects

| Topic | Path |
|---|---|
| Network Runner | [`manual/network-runner.md`](docs/manual/network-runner.md) |
| Network Object | [`manual/network-object.md`](docs/manual/network-object.md) |
| Network Behaviour | [`manual/network-behaviour.md`](docs/manual/network-behaviour.md) |
| Network Transform | [`manual/network-transform.md`](docs/manual/network-transform.md) |
| Network Project Config | [`manual/network-project-config.md`](docs/manual/network-project-config.md) |
| Network topologies | [`manual/network-topologies.md`](docs/manual/network-topologies.md) |
| Spawning | [`manual/spawning.md`](docs/manual/spawning.md) |
| Advanced spawning | [`manual/advanced/advanced-spawning.md`](docs/manual/advanced/advanced-spawning.md) |
| Scene loading | [`manual/scene-loading.md`](docs/manual/scene-loading.md) |
| PlayerRef | [`manual/playerref.md`](docs/manual/playerref.md) |
| Shared Mode master client | [`manual/shared-mode-master-client.md`](docs/manual/shared-mode-master-client.md) |
| Simulation Behaviour | [`manual/advanced/simulation-behaviour.md`](docs/manual/advanced/simulation-behaviour.md) |

## Data and input

| Topic | Path |
|---|---|
| Data transfer overview | [`manual/data-transfer/data-transfer.md`](docs/manual/data-transfer/data-transfer.md) |
| Networked properties | [`manual/data-transfer/networked-properties.md`](docs/manual/data-transfer/networked-properties.md) |
| Remote procedure calls | [`manual/data-transfer/rpcs.md`](docs/manual/data-transfer/rpcs.md) |
| Change detection | [`manual/data-transfer/change-detection.md`](docs/manual/data-transfer/change-detection.md) |
| Data streaming | [`manual/data-transfer/data-streaming.md`](docs/manual/data-transfer/data-streaming.md) |
| Bandwidth limits | [`manual/data-transfer/bandwidth-limits.md`](docs/manual/data-transfer/bandwidth-limits.md) |
| Eventual consistency | [`manual/data-transfer/eventual-consistency.md`](docs/manual/data-transfer/eventual-consistency.md) |
| Player input in Host and Server Mode | [`manual/input/player-input.md`](docs/manual/input/player-input.md) |
| Player input in Shared Mode | [`manual/input/shared-mode-input.md`](docs/manual/input/shared-mode-input.md) |
| INetworkStruct | [`manual/fusion-types/inetworkstruct.md`](docs/manual/fusion-types/inetworkstruct.md) |
| Network collections | [`manual/fusion-types/network-collections.md`](docs/manual/fusion-types/network-collections.md) |
| TickTimer | [`manual/fusion-types/ticktimer.md`](docs/manual/fusion-types/ticktimer.md) |

## Sync components, physics and movement

| Topic | Path |
|---|---|
| NetworkTRSP | [`manual/sync-components/network-trsp.md`](docs/manual/sync-components/network-trsp.md) |
| Network Mecanim Animator | [`manual/sync-components/network-mecanim-animator.md`](docs/manual/sync-components/network-mecanim-animator.md) |
| Addon sync components | [`manual/sync-components/addon-sync-components.md`](docs/manual/sync-components/addon-sync-components.md) |
| Physics overview | [`manual/physics/physics-overview.md`](docs/manual/physics/physics-overview.md) |
| Forecast Physics | [`manual/physics/physics-forecast.md`](docs/manual/physics/physics-forecast.md) |
| Physics with Forecast disabled | [`manual/physics/physics-forecast-disabled.md`](docs/manual/physics/physics-forecast-disabled.md) |
| Physics Addon for 2.1 | [`addons/physics-addon-2.1.md`](docs/addons/physics-addon-2.1.md) |
| Physics Addon for 2.0 | [`addons/physics-addon-2.0.md`](docs/addons/physics-addon-2.0.md) |
| Simple KCC addon | [`addons/simple-kcc.md`](docs/addons/simple-kcc.md) |
| Advanced KCC addon | [`addons/advanced-kcc/overview.md`](docs/addons/advanced-kcc/overview.md) |
| Networking controller code | [`concepts-and-patterns/networked-controller-code.md`](docs/concepts-and-patterns/networked-controller-code.md) |
| Animation | [`concepts-and-patterns/animation.md`](docs/concepts-and-patterns/animation.md) |

## Simulation and advanced topics

| Topic | Path |
|---|---|
| Fusion update loop | [`concepts-and-patterns/fusion-update-loop.md`](docs/concepts-and-patterns/fusion-update-loop.md) |
| Network simulation loop | [`concepts-and-patterns/network-simulation-loop.md`](docs/concepts-and-patterns/network-simulation-loop.md) |
| Time synchronization | [`manual/advanced/time-synchronization.md`](docs/manual/advanced/time-synchronization.md) |
| Lag compensation | [`manual/advanced/lag-compensation.md`](docs/manual/advanced/lag-compensation.md) |
| Interest management | [`manual/advanced/interest-management.md`](docs/manual/advanced/interest-management.md) |
| Interest management addon | [`addons/interest-management/overview.md`](docs/addons/interest-management/overview.md) |
| Send priority | [`manual/advanced/send-priority.md`](docs/manual/advanced/send-priority.md) |
| Network object provider, for pooling | [`manual/advanced/network-object-provider.md`](docs/manual/advanced/network-object-provider.md) |
| IL weaving | [`manual/advanced/network-object-weaving.md`](docs/manual/advanced/network-object-weaving.md) |
| Optimizations | [`concepts-and-patterns/optimizations.md`](docs/concepts-and-patterns/optimizations.md) |
| Finite state machine addon | [`addons/fsm.md`](docs/addons/fsm.md) |

## Connection, matchmaking and servers

| Topic | Path |
|---|---|
| Matchmaking API | [`manual/connection-and-matchmaking/matchmaking.md`](docs/manual/connection-and-matchmaking/matchmaking.md) |
| A sample using the SDK's Photon Menu to connect and start a match | [`game-samples/simple-fps/starting-the-game.md`](docs/game-samples/simple-fps/starting-the-game.md) |
| Regions | [`manual/connection-and-matchmaking/regions.md`](docs/manual/connection-and-matchmaking/regions.md) |
| Connection process in Host and Server Mode | [`manual/connection-and-matchmaking/connection-process.md`](docs/manual/connection-and-matchmaking/connection-process.md) |
| Lost connection and quick reconnect | [`manual/connection-and-matchmaking/lost-connection-handling.md`](docs/manual/connection-and-matchmaking/lost-connection-handling.md) |
| Disconnect info | [`manual/connection-and-matchmaking/disconnect-info.md`](docs/manual/connection-and-matchmaking/disconnect-info.md) |
| Authentication overview | [`manual/connection-and-matchmaking/authentication/overview-auth.md`](docs/manual/connection-and-matchmaking/authentication/overview-auth.md) |
| Custom authentication | [`manual/connection-and-matchmaking/authentication/custom-authentication.md`](docs/manual/connection-and-matchmaking/authentication/custom-authentication.md) |
| Connection encryption | [`manual/advanced/encryption.md`](docs/manual/advanced/encryption.md) |
| Dedicated servers | [`concepts-and-patterns/dedicated-server-overview.md`](docs/concepts-and-patterns/dedicated-server-overview.md) |
| Dedicated server sample | [`technical-samples/dedicated-server/fusion-dedicated-server.md`](docs/technical-samples/dedicated-server/fusion-dedicated-server.md) |
| Host migration sample | [`technical-samples/fusion-host-migration.md`](docs/technical-samples/fusion-host-migration.md) |
| Disconnect and reconnect sample | [`technical-samples/fusion-disconnect-reconnect.md`](docs/technical-samples/fusion-disconnect-reconnect.md) |
| WebGL sample | [`technical-samples/fusion-webgl.md`](docs/technical-samples/fusion-webgl.md) |
| Voice chat | [`concepts-and-patterns/voice-chat.md`](docs/concepts-and-patterns/voice-chat.md) |
| Consoles | [`consoles/overview.md`](docs/consoles/overview.md) |

## Testing and troubleshooting

| Topic | Path |
|---|---|
| Multi-peer mode, several peers in one editor | [`manual/testing-and-tooling/multipeer.md`](docs/manual/testing-and-tooling/multipeer.md) |
| Simulating network conditions | [`manual/testing-and-tooling/simulating-network-conditions.md`](docs/manual/testing-and-tooling/simulating-network-conditions.md) |
| Fusion Statistics for 2.1 | [`manual/testing-and-tooling/fusion-statistics-2.1.md`](docs/manual/testing-and-tooling/fusion-statistics-2.1.md) |
| Fusion Statistics for 2.0 | [`manual/testing-and-tooling/fusion-statistics-2.0.md`](docs/manual/testing-and-tooling/fusion-statistics-2.0.md) |
| Breakpoint support | [`manual/testing-and-tooling/breakpoint-support.md`](docs/manual/testing-and-tooling/breakpoint-support.md) |
| FAQ | [`troubleshooting/faq.md`](docs/troubleshooting/faq.md) |
| Known issues | [`troubleshooting/known-issues.md`](docs/troubleshooting/known-issues.md) |
| Analyzing disconnects | [`troubleshooting/analyzing-disconnects.md`](docs/troubleshooting/analyzing-disconnects.md) |
| Subscription error cases | [`troubleshooting/subscription-error-cases.md`](docs/troubleshooting/subscription-error-cases.md) |
| Glossary | [`reference/glossary.md`](docs/reference/glossary.md) |

## Sections not listed above

The package also holds game samples (`game-samples/`), technical samples (`technical-samples/`), industries samples and addons (`industries-samples/`), the remaining authentication providers (`manual/connection-and-matchmaking/authentication/`) and transcripts of video tutorials (`video-tutorials/`). Find their pages in `docs/index.md`.

## Outside the package

| Topic | Page |
|---|---|
| Fusion 2 API reference | https://doc-api.photonengine.com/en/fusion/v2/index.html |
| Voice for Fusion | https://doc.photonengine.com/voice/current/getting-started/voice-for-fusion |
| Samples overview | https://www.photonengine.com/samples |
| Pricing | https://www.photonengine.com/fusion/pricing |
