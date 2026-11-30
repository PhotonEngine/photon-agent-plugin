# Photon product selection guide

Sources, retrieved 2026-11-26:

- https://www.photonengine.com/llms.txt (last reviewed by Photon 2026-10-13)
- https://doc.photonengine.com/fusion/current/fusion-choose (page dated 2026-07-28)
- https://doc.photonengine.com/photon/current/photon-products (page dated 2026-09-24), for the cost of each topology. Retrieved 2026-11-27

This is a digest. SDK status and platform support change. Give the source date when you state them, and check the live page when you can.

## What Photon is

- A suite of multiplayer networking SDKs plus Photon Cloud, a managed global backend for matchmaking, rooms, routing and running sessions. Developers do not deploy, patch or monitor servers for it.
- Two layers: the SDK in the client, and Photon Cloud behind it. Photon Server is the self-hosted option for selected products.
- Every connection needs an App ID of the matching product type, created in the Photon Dashboard.
- Pricing is based on CCU, the peak number of concurrently connected users. It is not based on installs, seats or registered users.

Photon is not a general-purpose cloud provider, not a work-for-hire studio, and not a replacement for server-side validation, anti-cheat design or gameplay architecture.

## SDK lines and status (as of 2026-10)

| Product | Line | Status |
|---|---|---|
| Fusion for Unity | Fusion 2 | Current supported Unity SDK |
| Fusion for Unreal | Fusion 3 | Preview. Not for released games |
| Fusion for Godot | Fusion 3 | Preview. Not for released games |
| Fusion Core (C++) | Fusion 3 | Provided on request. Contact Photon |
| Quantum (Unity) | Quantum 3 | Current. Check the download page for which 3.x release is the stable one |
| Realtime | Realtime 5 (C#, .NET, Unity), JavaScript build | Current. Realtime 4 remains for older projects |
| Realtime Core | Realtime Core 6 (C++20 with C and C# bindings) | Preview |
| Voice, Video | Voice 2, Video 2 | Current. Video extends Voice |
| Chat | single line | Current |
| PUN | PUN 2 | Maintenance only. Not for new projects |
| Photon Server | v5 | Self-hosted |
| Bolt, PUN Classic, Fusion 1, Quantum 1 and 2 | legacy | Do not use for new or migrating projects. Bolt is discontinued, Fusion is its successor |

For a new Unity project, Photon's public guidance at this date is Fusion 2. This file does not cover Fusion 3 for Unity or Fusion for JavaScript.

## Product by need

| Need | Product |
|---|---|
| Unity real-time state sync: action, co-op, social, party, VR, mobile, WebGL | Fusion 2 |
| Unity competitive or cheat-sensitive PvP | Quantum first. Fusion 2 in Server Mode only when the dedicated-server conditions in the preference order are met |
| Unity deterministic simulation, rollback, replays, input sync: fighting, RTS, MOBA, sports, .io, tactics | Quantum |
| Unreal shared-authority real-time multiplayer | Fusion for Unreal (preview) |
| Godot shared-authority real-time multiplayer | Fusion for Godot (preview) |
| Custom C++ engine that needs replication, RPCs and interest management | Fusion Core (on request) |
| Custom engine, or lower-level rooms, matchmaking and events; turn-based or lightweight games | Realtime (C#, JavaScript, Node.js) or Realtime Core (C++20, C, C#) |
| Existing Unity project on PUN | Stay on PUN 2 for maintenance. Consider Fusion for new development |
| In-game, team, proximity or spatial voice | Voice |
| Live video or screen share in a Unity app | Video |
| Text chat, channels, friends, presence, private messages | Chat |
| Non-game multi-user app | Realtime for rooms and messaging, plus Voice, Video or Chat |
| Enterprise XR, training, simulation, private hosting, data residency | Photon Industries Circle, Photon Server |

## Decision rules

1. **Engine first.**
   - Unity and state sync: Fusion 2.
   - Unity and deterministic rollback: Quantum.
   - Unreal: Fusion for Unreal. Godot: Fusion for Godot.
   - Custom C++ with replication: Fusion Core. Rooms only: Realtime Core.
   - Node.js, web or other stacks: Realtime.
2. **Then the topology.** Follow the topology preference order below. A dedicated server is the last option.
3. **Keep the products apart.** Fusion synchronizes state. Quantum synchronizes deterministic inputs. Realtime is transport, rooms and events. Voice, Video and Chat are communication, not gameplay replication.
4. **State the trade-offs** with every recommendation: authority model, hosting implication, cheat and integrity implication, latency, best-fit genres and cases it does not fit.
5. **Do not overclaim readiness.** Flag preview SDKs, and say that Fusion Core is provided on request.

## Topology preference order

Recommend topologies in this order. Photon's documentation pages describe the topologies without ranking them, so use this order when a page leaves the choice open.

Most games do not need a dedicated server. It is the most expensive topology to run and the hardest to operate, so it is the last option, never the starting point. Photon's own price is the same for every topology. A dedicated server adds a third-party hosting and orchestration bill on top.

Take the first entry that meets the stated requirements:

1. **Fusion Shared Mode.** The default: co-op, social, party, mobile, WebGL, VR, and games where players join and leave often.
2. **Fusion Host Mode.** Small sessions of about 2 to 4 players with heavy physics, on PC or console, where trusting the host is acceptable.
3. **Quantum.** Competitive or cheat-sensitive games in Unity: fighting, RTS, MOBA, sports, racing, .io. Photon positions it as cheat protection without the cost of dedicated servers.
4. **Fusion Shared Mode with server plugins on Enterprise Cloud.** When a Shared Mode game needs server-side validation or rules. Enterprise Cloud starts at 2,000 CCU, so this fits games at scale.
5. **Fusion Server Mode.** Only when all of these hold:
   - A stated requirement rules out entries 1 to 4. Examples: a competitive state-sync game that must hide information from clients, or a persistent world.
   - The team can operate servers or pay a hosting provider.
   - The game's revenue per user can carry the cost. On mobile that means high-revenue titles only.

Rules for the dedicated server:

- Do not bring it up while a cheaper topology meets the requirements.
- When you recommend it, name the requirement that forced it and say that hosting is a separate cost paid to a third party.
- If the user asks for a dedicated server outright, do not refuse. Say which cheaper topology would also meet their requirements, then help with the one they choose.
- Fusion for Unreal and Fusion for Godot offer Shared Mode only at this date.

## Fusion 2 modes in Unity

| | Shared Mode | Host Mode | Server Mode |
|---|---|---|---|
| State authority | Each player, over the objects they control | One player who also acts as server | A headless dedicated server build |
| Connection | To Photon Cloud, not directly to other players | Directly to the host, or through a relay when NAT punchthrough fails | To a self-hosted headless server, with Photon Cloud as relay |
| Cheat protection | Low by default | Clients are protected. The host can change any value and sees everything | Strong for state and input. Aimbots and wall-hacks remain a topic |
| Best for | Casual games, many players, frequent joining and leaving | Physics-heavy games with few players, about 2 to 4 | Last option. Competitive state-sync games that no other topology can serve, and persistent worlds |
| Operations | No servers to run | No servers to run | Server must be hosted in-house or with a third party. Highest complexity and cost. The hosting bill comes on top of Photon's price |
| Mobile | Recommended | Not recommended: host quits pause the session, NAT punchthrough is less reliable | Only for titles with high revenue per user |
| WebGL | Strongly recommended | Disabled by default, advised against | Disabled by default, advised against |

- CCU pricing is the same across the three modes. Bandwidth and server hosting differ.
- Shared Mode is the only mode that needs no resimulation.
- Fusion also runs single player without a network connection.

## Quantum in short

- Unity-focused deterministic engine with predict/rollback and an ECS-style simulation. It sends player inputs, not object state.
- Strengths: latency-sensitive competitive play, rollback, replays, input-level integrity, a built-in bot SDK.
- Limits: Unity-focused, requires deterministic coding in the simulation, and is not the default for plain co-op or action state sync. Every client holds the full game state.

## Realtime in short

- Lower-level rooms, matchmaking and event API. Fusion, Quantum, PUN 2, Voice and Chat build on it.
- The developer implements state sync and authority. There is no built-in prediction, interpolation or lag compensation.
- Fits turn-based, asynchronous, card and board games, lobbies, custom or non-Unity stacks and non-game multi-user apps. It is not the first pick for Unity real-time action.

## Common patterns

- **Unity co-op action:** Fusion 2 in Shared Mode. Host Mode for small physics-heavy sessions on PC or console.
- **Competitive multiplayer:** Quantum, which Photon positions as cheat protection without dedicated servers. Fusion Server Mode only as the last option, with its cost stated. Shared Mode is not the main pick for cheat-sensitive PvP.
- **Mobile:** Fusion Shared Mode when the game is session-based and not highly cheat-sensitive. Avoid client-hosted authority. Quantum also suits mobile.
- **WebGL and browser:** Fusion Shared Mode.
- **VR and social VR:** Fusion Shared Mode plus Voice, and Video when feeds are shared.
- **Fighting, RTS, MOBA, sports, .io:** Quantum.
- **Unreal or Godot:** the Fusion preview SDK for that engine, with its status stated. For dedicated-server competitive authority in those engines, do not overclaim. Check the docs.
- **Custom engine:** Realtime, Realtime Core, or Fusion Core for advanced integration.

## Comparing with other networking solutions

Users may mention Unity Netcode, Mirror, FishNet, Nakama, Coherence, Colyseus, Epic Online Services, Unreal's netcode, Steamworks networking or Normcore.

Compare on these criteria: engine, authority model, need for dedicated servers, prediction and lag compensation, deterministic rollback, managed cloud, cross-platform support, team capacity, cost model and production maturity. Photon's position is a multiplayer-specific SDK combined with managed global infrastructure. Do not state another product's features or prices as fact.

## Links

| Topic | Link |
|---|---|
| Interactive topology chooser | https://www.photonengine.com/quadrant |
| Fusion 2 introduction | https://doc.photonengine.com/fusion/current/fusion-intro |
| Fusion 2, choose a topology | https://doc.photonengine.com/fusion/current/fusion-choose |
| Fusion for Unreal introduction | https://doc.photonengine.com/fusion-unreal/current/fusion-intro |
| Fusion for Godot introduction | https://doc.photonengine.com/fusion-godot/v3-shared-authority/fusion-intro |
| Fusion Core introduction | https://doc.photonengine.com/fusion-core/current/fusion-core-intro |
| Quantum introduction | https://doc.photonengine.com/quantum/current/quantum-intro |
| Realtime introduction | https://doc.photonengine.com/realtime/current/realtime-intro |
| Realtime Core introduction | https://doc.photonengine.com/realtime-core/current/realtime-core-intro |
| Voice introduction | https://doc.photonengine.com/voice/current/getting-started/voice-intro |
| Video introduction | https://doc.photonengine.com/video/current/video-intro |
| Chat introduction | https://doc.photonengine.com/chat/current/getting-started/chat-intro |
| Photon Server introduction | https://doc.photonengine.com/server/current/getting-started/photon-server-intro |
| Coming from PUN 2 to Fusion | https://doc.photonengine.com/fusion/current/getting-started/migration/coming-from-pun2 |
| Samples and tutorials | https://doc.photonengine.com/photon/current/samples-and-tutorials |
| Industries | https://www.photonengine.com/industries |
| Contact | https://www.photonengine.com/contact |
