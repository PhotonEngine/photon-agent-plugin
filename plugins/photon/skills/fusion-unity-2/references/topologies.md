# Fusion 2 modes

Sources:

- `fusion-choose.md` (page dated 2026-07-28) and `manual/network-topologies.md` (page dated 2026-06-11) from the documentation package of Fusion 2.1.5 Release Candidate, build 2599
- https://doc.photonengine.com/photon/current/photon-products (page dated 2026-09-24), retrieved 2026-11-26

This is a digest. For details of a mode, read the manual page [`manual/network-topologies.md`](docs/manual/network-topologies.md). `doc-map.md` explains where the manual pages are.

The manual also calls the modes Shared Authority, Client Host and Dedicated Server.

## The three modes

| | Shared Mode | Host Mode | Server Mode |
|---|---|---|---|
| `GameMode` | `GameMode.Shared` | `GameMode.Host` for the host and `GameMode.Client` for the other players. `GameMode.AutoClientOrHost` makes the first player the host | `GameMode.Server` for the server and `GameMode.Client` for the players |
| State authority | Each player, over the objects they control | One player, who also acts as the server | A headless dedicated server build |
| Connection | To Photon Cloud, not directly to other players | Directly to the host, or through a relay when NAT punchthrough fails | To a self-hosted headless server, with Photon Cloud as relay |
| Cheat protection | Low by default. A player can change any networked property or send RPCs at any time | Clients are protected. The host can change any value and sees full information | Strong. Speed hacks and memory modification are prevented when `NetworkInput` and networked properties are used. Aimbots and wall-hacks remain, and object interest can limit them |
| Suited to | Casual games, many players, players joining and leaving often | Physics-heavy games and sessions with few players, about 2 to 4 | Competitive games with many users, and games that need persistence |
| Operations | No server to run | No server to run. Low cost | The server has to be hosted in-house or by a third party. Highest complexity and cost |

Fusion also runs in single player with no network connection, as `GameMode.Single`. The logic then runs as in Host Mode, with no changes to the code.

## Platform guidance

- **Mobile:** Shared Mode is recommended. Host Mode is not recommended, because a host quitting pauses the session while a new host takes over, and NAT punchthrough succeeds less often on mobile. Server Mode is recommended on mobile only for titles with high revenue per user.
- **WebGL:** Shared Mode is strongly recommended. Host and Server modes are disabled by default in WebGL builds. They can be enabled with the setting "Enable ClientServer Modes in WebGL builds" in `NetworkProjectConfig`. Photon advises against it, because WebGL is single-threaded, is suspended in background tabs and always uses a relay.

## Cost

- CCU pricing is the same for all three modes.
- Bandwidth differs. Shared and Host modes relay through the cloud, so bandwidth is a cost factor there. In Server Mode the cost depends on the server provider.
- Only Server Mode needs a separately hosted server.

## Other facts

- Shared Mode is the only mode that needs no resimulation.
- In Shared Mode a client has state authority over the objects it spawns. It can release it to other clients, and clients can optionally be allowed to take it. The Photon room controls these changes and holds a complete copy of the networked state.
- In Host Mode about 1 in 10 players connects through a relay, because a direct connection cannot be established.
- Photon does not provide servers for hosting a dedicated Fusion server.
- In Shared Mode, optional custom server plugins can add validation, rules and security on the cloud side without dedicated servers. They are available on Enterprise Cloud.
- When a game needs deterministic rollback, frame-exact results or replays, Photon Quantum is the alternative. That is the `quantum-unity` skill.

## Starting points per mode

Paths as in `doc-map.md`. The packaged copy of each page is under `docs/`.

| Mode | Page |
|---|---|
| Shared | `tutorials/shared-mode-basics/overview.md` |
| Host and Server | `tutorials/host-mode-basics/overview.md` |
| Dedicated server overview | `concepts-and-patterns/dedicated-server-overview.md` |
| Dedicated server sample | `technical-samples/dedicated-server/fusion-dedicated-server.md` |
| Host migration sample | `technical-samples/fusion-host-migration.md` |
| WebGL sample | `technical-samples/fusion-webgl.md` |
