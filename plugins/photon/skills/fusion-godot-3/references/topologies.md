# Modes and topologies: Fusion 3 for Godot

Digest of the manual page Choose a Topology, as fetched 2026-12-02, for 3.0.0 preview build 684. Source: [`getting-started/choose-topology.md`](docs/v3-shared-authority/getting-started/choose-topology.md). Read that page before recommending a topology. Costs and plans belong to the `photon-get-started` skill.

A **mode** is the programming model. A **topology** is the network arrangement. The topology decides the mode.

| Topology | Mode | State authority | `fusion/simulation/mode` | Replicator |
|---|---|---|---|---|
| Shared-Authority | Shared-Authority | Each client, for the objects it owns | Shared, the default | `FusionSharedReplicator` |
| Client-Host | Client-Server | One player's machine, the master client | Client Server | `FusionServerReplicator` |
| Dedicated Server | Client-Server | A headless Godot build that creates the room | Client Server | `FusionServerReplicator` |

In every topology the Photon Cloud room caches the state, distributes it and serves it to late joiners. Authorities write to the cloud, never directly to other clients, so player IP addresses are not exposed.

The master client is the first player to create or join the room. In Client-Server mode it is the simulation server. In Shared-Authority mode it signals scene loads and usually spawns and controls NPCs.

## Comparison

From the manual's table.

| | Shared-Authority | Dedicated Server | Client-Host |
|---|---|---|---|
| Best for | Co-op, casual, party, sandbox, social | Ranked competitive, shooters, battle royale, esports | Friend co-op, small survival, casual competitive |
| Cheat protection | Clients write their own state. Server plugins can add validation later | The server validates all state | The host validates state, but is a player and could cheat |
| Operation | None. The Photon Cloud handles everything | Hosting, orchestration and monitoring by the developer | None. The master client is the host |
| Cost | CCU and bandwidth | CCU, bandwidth and hosting per match | CCU and bandwidth |
| Reliability | Survives any client leaving | Lasts for the match | The host can disconnect, crash or be sent to the background |
| Mobile and web | Strongly recommended | Hosting cost prohibitive for free-to-play | Not viable: apps and browser tabs are unreliable hosts |

The manual's advice: if unsure, start with Shared-Authority. Choose Dedicated Server when fairness or ranked play justifies hosting. Choose Client-Host for server-authoritative play without hosting, when a player's machine as host is acceptable. For games suited to determinism, such as fighting games, RTS and physics-heavy brawlers, the manual points to Photon Quantum, which has no Godot SDK.

## How the code differs

| | Shared-Authority mode | Client-Server mode |
|---|---|---|
| Who writes state | The owning client, directly, behind `has_authority()` | The simulation server, after it executed input |
| Who spawns | Any client. The spawner owns what it spawns | Only the master client. Clients ask by RPC |
| Player movement | Read input and move in `_process` or `_physics_process` on the owner | Pack input, `queue_input()`, move in the `on_process_input` handler, which runs on the predicting client and on the server |
| Authority API | `has_authority()`, `get_owner_id()`, `want_authority()`, owner modes Transaction, Player Attached, Dynamic, Master Client | `has_authority()` is true on the server. `has_input_authority()`, `set_input_authority()`, owner mode `PLAYER_PREDICTED` |
| Prediction | None | Built in. A wrong prediction is corrected through `state_reset` |
| RPC use | To the owner of an object, to change what the sender does not own | From a client to the master client as a request, and from the server as a short notification |
| Cleanup when a player leaves | Player Attached objects are despawned automatically | The master client despawns in `Fusion.player_left` |

There is no separate server executable. In Client-Server mode the peer that creates the room is the server, and `Fusion.is_master_client()` tells the two roles apart. The same code runs as Client-Host or as Dedicated Server.

## Changing later

- Between Shared-Authority and Client-Server: heavy. Replication and RPC patterns differ, so most networking code is reworked.
- Between Client-Host and Dedicated Server: light. The code is the same and the change is one of deployment.

## Which manual tree to read

- Shared-Authority: `docs/v3-shared-authority/`. Start with [`getting-started/quick-start-guide.md`](docs/v3-shared-authority/getting-started/quick-start-guide.md) and [`manual/replication/ownership-modes.md`](docs/v3-shared-authority/manual/replication/ownership-modes.md).
- Client-Server: `docs/v3-client-server/`. Start with [`getting-started/quick-start-guide.md`](docs/v3-client-server/getting-started/quick-start-guide.md) and [`manual/replication/prediction-and-input.md`](docs/v3-client-server/manual/replication/prediction-and-input.md).

The online index marks the Client-Server tree "not the current version". It is the other mode of the same SDK, not an older release. The samples exist only for Shared-Authority.
