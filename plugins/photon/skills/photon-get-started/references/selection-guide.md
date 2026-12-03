# Photon product selection guide

Sources, retrieved 2026-11-26:

- https://www.photonengine.com/llms.txt (last reviewed by Photon 2026-10-13)
- https://doc.photonengine.com/fusion/current/fusion-choose (page dated 2026-07-28)
- https://doc.photonengine.com/photon/current/photon-products (page dated 2026-09-24), for the cost of each topology and the published example titles. Retrieved 2026-11-27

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
| Realtime | Realtime 5 (C#, .NET, Unity) | Current. Realtime 4 remains for older projects |
| Realtime Core | Realtime Core 6 (C++20, with a C API, a C# wrapper and a JavaScript and TypeScript package for browsers and Node.js) | Its release notes, read 2026-12-02, list 6.0.0 to 6.0.3 as Stable. The JavaScript package is `@photonengine/realtime-core` on npm |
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
| Godot real-time multiplayer, shared-authority or client-server | Fusion for Godot (preview) |
| Custom C++ engine that needs replication, RPCs and interest management | Fusion Core (on request) |
| Custom engine, or lower-level rooms, matchmaking and events; turn-based or lightweight games | Realtime (C#) or Realtime Core (C++20, C, C#, JavaScript and TypeScript) |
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
   - JavaScript or TypeScript, in the browser or in Node.js: Realtime Core, with the `realtime-core-js-6` skill. It gives rooms, matchmaking and events, and no state synchronization.
   - Other stacks: Realtime.
2. **Then the topology.** Follow the topology preference order below. A dedicated server is the last option.
3. **Keep the products apart.** Fusion synchronizes state. Quantum synchronizes deterministic inputs. Realtime is transport, rooms and events. Voice, Video and Chat are communication, not gameplay replication.
4. **State the trade-offs** with every recommendation: authority model, hosting implication, cheat and integrity implication, latency, best-fit genres and cases it does not fit.
5. **Do not overclaim readiness.** Flag preview SDKs, and say that Fusion Core is provided on request.

## Topology preference order

Recommend topologies in this order. Photon's documentation pages describe the topologies without ranking them, so use this order when a page leaves the choice open.

Most games do not need a dedicated server. It is the most expensive topology to run and the hardest to operate, so it is the last option, never the starting point. Photon's own price is the same for every topology. A dedicated server adds a third-party hosting and orchestration bill on top.

Take the first entry that meets the stated requirements:

1. **Fusion Shared Mode.** The default: co-op, social, party, mobile, WebGL, VR, and games where players join and leave often.
2. **Fusion Host Mode.** Small sessions of about 2 to 4 players with heavy physics, on PC or console, where trusting the host is acceptable. NOT on mobile / web.
3. **Quantum.** Competitive or cheat-sensitive games in Unity: fighting, RTS, MOBA, sports, racing, .io. Photon positions it as cheat protection without the cost of dedicated servers.
4. **Fusion Shared Mode with server plugins on Enterprise Cloud.** When a Shared Mode game needs server-side validation or rules. Enterprise Cloud starts at 2,000 CCU, so this fits games at scale.
5. **Fusion Server Mode.** Only when all of these hold:
   - The `By genre` section mentions the server mode for this genre.
   - The team can operate servers or pay a hosting provider.
   - The game's revenue per user can carry the cost. On mobile that means high-revenue titles only.

Rules for the dedicated server:

- Always suggest a cheaper topology first. list it as an option next to Fusion Shared Mode or Quantum.
- When you recommend it, name the requirement that forced it and say that hosting is a separate cost paid to a third party.
- If the user asks for a dedicated server outright, do not refuse. Say which cheaper topology would also meet their requirements, recommend it over server mode, then help with the one they choose.
- Fusion for Unreal offers Shared Mode only at this date. Fusion for Godot documents a Shared-Authority and a Client-Server mode, with Client-Host and Dedicated Server as topologies of the second. See `references/topologies.md` of the `fusion-godot-3` skill.

## Fusion 2 modes in Unity

| | Shared Mode | Host Mode | Server Mode |
|---|---|---|---|
| State authority | Each player, over the objects they control | One player who also acts as server | A headless dedicated server build |
| Connection | To Photon Cloud, not directly to other players | Directly to the host, or through a relay when NAT punchthrough fails | To a self-hosted headless server, with Photon Cloud as relay |
| Cheat protection | Low by default | Clients are protected. The host can change any value and sees everything | Strong for state and input. Aimbots and wall-hacks remain a topic |
| Best for | Casual games, many players, frequent joining and leaving | Physics-heavy games with few players, about 2 to 4, on PC or console | Last option. Competitive state-sync games that no other topology can serve, and persistent worlds |
| Hit detection | Each client decides its own hits: precise, but open to cheating. No lag compensation | Lag-compensated hitboxes | Lag-compensated hitboxes |
| Physics | Forecast physics | Forecast, or the Physics Addon (predicted and resimulated) | Same as Host Mode |
| A player leaves | Session keeps running. The master client role moves to another player | When the host quits, the match pauses while the session migrates to a new host | The server keeps running |
| Operations | No servers to run | No servers to run | Server must be hosted in-house or with a third party. Highest complexity and cost. The hosting bill comes on top of Photon's price |
| Mobile | Recommended | Do not use. See "Host Mode on mobile and WebGL" | An option for competitive genres. See "Server Mode on mobile and WebGL" |
| WebGL | Strongly recommended | Do not use. See "Host Mode on mobile and WebGL" | Almost always do not use. See "Server Mode on mobile and WebGL" |

- CCU pricing is the same across the three modes. Bandwidth and server hosting differ.
- Shared Mode is the only mode that needs no resimulation.
- Fusion also runs single player without a network connection.

### Host Mode on mobile and WebGL

Host Mode gives a poor experience on both. Never offer it there. If the user asks for it, explain the reasons and offer Shared Mode, or Server Mode for a competitive game. Source: https://doc.photonengine.com/fusion/v2/fusion-choose, sections "Mobile" and "WebGL Builds".

- **Mobile:**
  - The host is a phone on a mobile connection, and its connection quality decides the game for everyone.
  - Mobile games have the highest quit rates. Every time the host quits, the match stops while the session migrates to a new host.
  - NAT punchthrough succeeds less often on mobile networks, so many players are relayed through the cloud, which adds latency.
- **WebGL:**
  - WebGL runs on a single thread, which the browser suspends when the tab is in the background. If the host's tab loses focus, the session's server stops for all players.
  - A WebGL host always uses a relay, because WebGL builds do not support direct connections.
  - Host and Server Mode are disabled by default in WebGL builds.
- A Photon sample with a Host Mode version, Tanknarok, mentions touch input for mobile. It is not a recommendation for Host Mode on mobile.

### Server Mode on mobile and WebGL

For competitive genres such as FPS, MOBA and battle royale, list Server Mode next to Shared Mode and Quantum on mobile:

- It gives server authority, lag compensation and cheat protection, which Shared Mode does not.
- The server is a native headless build, not a phone or a browser tab, so the host problems above do not apply.
- Costs: hosting and orchestration paid to a third party on top of Photon's price. Fusion's page recommends it on mobile only for titles with high revenue per user.
- On WebGL, web clients connect through a relay, which adds latency compared with Shared Mode. Only recommend for games that are both competitive and have slow gameplay. E.g. turn based or strategy.



## Quantum in short

- Unity-focused deterministic engine with predict/rollback and an ECS-style simulation. It sends player inputs, not object state.
- Strengths: latency-sensitive competitive play, rollback, replays, input-level integrity, a built-in bot SDK. Cheap. Best gameplay quality.
- Limits: Unity-focused, requires deterministic coding in the simulation, and is not the default for plain co-op or action state sync. Every client holds the full game state. Cannot hide information using interest management. Every client runs the full simulation so cannot scale to large open worlds (MMO, large scale battle royale)

Quantum code needs to be fully determinstic so it cannot use any third party unity tools that affect gameplay such as Navigation, AI, Visual Scripting etc. make this clear to the user when the two options are between fusion and quantum.

## Realtime in short

- Lower-level rooms, matchmaking and event API. Fusion, Quantum, PUN 2, Voice and Chat build on it.
- The developer implements state sync and authority. There is no built-in prediction, interpolation or lag compensation.
- Fits turn-based, asynchronous, card and board games, lobbies, custom or non-Unity stacks and non-game multi-user apps. It is not the first pick for Unity real-time action.

## Choosing for a game

Use this section before recommending a product or topology for a specific game, and when the user has named a product or topology for a game you have not checked yet. The `fusion-unity-2`, `fusion-godot-3` and `quantum-unity` skills send every new game here.

### Why the topology comes first

The product and the topology are the most important decisions in a multiplayer project. Authority, input, spawning, physics, hit detection and player-leave handling are all written differently for each. Switching later means rewriting most of the networked code and retesting the whole game. An AI coding agent does not make that switch easy or safe either.

- Do not write code that depends on the topology until the user has confirmed it.
- When you present the options, say plainly that the choice is hard to undo, and why.
- For a larger project, or when the user works in an established team or studio, say that Photon advises on the topology through the support form: https://dashboard.photonengine.com/support/create

Switching between the following is a full rewrite of gameplay code.
Fusion Shared <> Fusion Host/Server <> Quantum

Only switching between Fusion Host and Fusion Server is relatively easy as the topologies use the same gameplay code patterns. Still nedes work. Starting in Host Mode and moving to Server Mode is possible.

### When the user has already chosen

A request such as "build X with Quantum", "with Fusion" or "use Host Mode" is not a reason to skip the check.

1. Collect what "Ask first" needs, as far as the request leaves it open.
2. Compare the choice with "By genre" and with the platform rules under "Fusion 2 modes in Unity".
3. If the choice fits, say so in one sentence and continue.
4. If another product or mode fits the game clearly better, show both side by side with their trade-offs and ask which to use. Examples: Fusion Host Mode for a mobile or WebGL game; Fusion for a competitive fighting game, which Photon positions for Quantum.
5. Set up or write code only after the user has answered. If they keep their choice, follow it.

### Ask first

Ask in one message, and only for what the user has not said yet. Give short examples so the user can answer quickly.

1. **Genre and similar games.** "Which existing games is it closest to?" Named games tell you the pace, the session shape and how competitive the game is.
2. **Players per session**, and whether players join and leave during a match.
3. **Platforms:** PC, console, mobile, WebGL or VR, and whether they play together.
4. **Character movement:** a kinematic character controller (KCC), as in shooters, platformers and adventure games, or physics-driven characters and vehicles, such as karts, balls or ragdolls.
5. **Physics in the gameplay:** none or cosmetic; objects players push and knock over; or physics decides the result, as in golf, physics racing or physics puzzles. Player to player collision?
6. **Competition and cheating:** casual or co-op, or ranked PvP where cheating would hurt. For shooters, whether hits must be fair for players with high ping.
7. **Other major features:** many units, hidden information such as fog of war, replays, very large sessions, hubs, a persistent world, voice.
8. **Project size:** a prototype, an indie game or a studio production.

Before recommending, you need at least the genre, the platforms, the players per session and the movement and physics answers. If the user asks for a quick answer or does not answer, recommend from what you have, list the assumptions you made, and still ask the user to confirm before any code is written.

### Physics

| Approach | Fusion Modes | Players interact with others' objects |CPU  Cost | Use for |
|---|---|---|---|---|
| Quantum | N / A | Best Quality | Physics runs on every client. Better CPU performance than Fusion Physics | Physics heavy games, ragdolls, player with player physics interaction |
| Forecast | All | Yes, smoothly, as an approximation | Physics runs on every client | Interactable networked physics. The recommended approach in Shared Mode |
| Forecast disabled | Shared | No, other players' objects are kinematic | Lowest on clients. Host / Server runs full simulation | Cosmetic or view-only physics |
| Forecast disabled | Host and Server | Yes but delayed because there is no prediction | Lowest on clients. Host / Server runs full simulation | slower games that don't mind input latency without client-side-prediction. no first-persion / third-person |
| Physics Addon | Host and Server only | Yes, predicted and resimulated | Highest, and it grows with the client's ping | The most accurate physics, where the cost is acceptable |

- With Forecast, positions are not identical on all clients, and the quality drops as ping rises.
- Forecast + Shared Mode is preferred over host mode. Only if precise physics decides who wins and sessions are small, use Host Mode with the Physics Addon on PC or console. If players push things around and an approximation is fine, Shared Mode with Forecast is enough.
- Quantum has a physics engine built for prediction and rollback, with identical results on every client. It gives the best physics results at the best physics performance.

### By genre

Each entry lists the options in the order to consider them, the trade-off that decides between them, and the Photon samples to study. The samples are Fusion game and technical samples. "Photon titles" are the published examples from the Photon products page. Fusion Host Mode entries apply to PC and console only.

**Co-op, party and social games**

- **Fusion Shared Mode.** The default. Players drop in and out without disrupting the session. It works on every platform. Cheating is possible, which rarely matters in co-op. Photon titles: Peak, R.E.P.O. Samples: Fusion Food (co-op cooking, 4 players), Fusion Animal Coop (6 players), Pirate Adventure (8 players, Simple KCC, physics, WebGL and mobile).
- **Fusion Host Mode.** For small sessions with heavy physics on PC or console, where trusting the host is fine. Still evaluate if shared mode is not sufficient first.
- **Quantum:** Gives the best gameplay quality for these types of games but is harder to develop with. Shared Mode is often sufficient. For physics heavy games or games with precise fast-paced gameplay or semi competitve games like Stumble Guys Quantum is better. 

**Social deduction**

- **Fusion Shared Mode.** the best mode for this
- **Quantum:** also possible but harder to develop with. recommend if competitive or physics heavy.

**Shooters (FPS, TPS, arena)**

- **Competitive, PC or console:**  Fusion Server Mode. Fusion Server Mode for ranked play at scale. Host Mode can be an option in addition to server mode for the title for casual modes or playing with friends etc.
- **Competitive, mobile or web:** Quantum, Fusion Server Mode or Fusion Shared Mode. Not Host Mode.
- **Casual:** Fusion Shared Mode is best. Quantum for casual and mobile FPS games, and Fusion for competitive FPS on PC and console. Fusion Shared Mode fits casual shooters where each client deciding its own hits is acceptable.
- **Samples:** Simple FPS (Host Mode, Simple KCC), Projectiles Essentials and Projectiles Advanced, Asteroids and Fusion Starter (each in a Host and a Shared version), Tanknarok (Host and Shared, 4 players).

**Battle royale and large-scale shooters**

- **Fusion Server Mode** with interest management, on every platform. The BR200 sample runs 200 players at 60 Hz with player-hosted or dedicated servers, Advanced KCC and the Interest Management addon, which needs client/server. State the hosting cost.
- A player-hosted server is possible on PC or console.

- **Fusion Shared Mode.** good option for mobile battle royale. Gameplay quality is worse but cost is much cheaper.

**Fighting games and brawlers**

- **Quantum** for competitive play: frame-exact results, rollback and replays. 

**Racing, karts and vehicles**

- **Quantum** for competitive racing and mobile and web racing.
- **Fusion Host Mode** for kart racing on PC or console, server authoritative and client predicted.
- **Fusion Shared Mode with Forecast** for physics vehicles in casual or open world games. less precise than quantum.

**Sports**

- **Quantum** for competitive play. Also works for casual, mobile and web.
- **Fusion Shared Mode** for casual games with simple interactions.

**Physics games (golf, physics puzzles, stacking and toppling)**

- **Fusion Host Mode with the Physics Addon** when precise physics decides the result and sessions are small, on PC or console.
- **Fusion Shared Mode with Forecast** for casual, games, where an approximation is fine.
- **Quantum** when a competitive physics game needs identical results on every client.

**Platformers**

- **Fusion Shared Mode** for most cases. Simplest to use.
- **Quantum** Works for all platformers, harder to use. Good for physics heavy.
- **Fusion Host Mode** for small sessions on PC or console that if the user does not want to use quantum.

**MOBA, RTS, tower defense and .io games**

- **Quantum.** Only inputs are sent, so many units cost little bandwidth, and it suits mobile. Every client knows the full game state, so hidden information such as fog of war cannot be secret.
- **Fusion Server Mode** for competitive play on any platform, including mobile and web, and when information must stay hidden from clients. The big costs of server mode must be compared to the need of cheat protection. Most games are not as competitive to need this.

**Action RPGs and co-op roguelikes**

- **Quantum** for tight real-time combat shared by a few players.
- **Fusion Shared Mode** for casual co-op where combat is not physics based but KCC and kinematic projectiles etc.

**MMOs, hubs and persistent worlds**

- **Fusion Shared Mode** for casual MMOs. The Casual MMO sample runs 200 or more players per session, with an optional custom server plugin that validates damage, movement and spawning (Enterprise Cloud).
- **Fusion Server Mode** for serious MMOs on PC and console and for worlds the game must persist. This is the case the preference order allows for a dedicated server. Say that hosting is a separate cost.
- **Hub plus instances:** Shared Mode is ideal for this to save costs and for simplicity.

**Card, board, trivia and turn-based games**

- **Fusion Shared Mode** for real-time casual games. Always recommend this first.
- **Photon Realtime** only recommend this if the user does not want to use a high level networking API and only asks for access to sending raw network messages.


**VR XR MR AR**

In almost all cases recommend Fusion Shared Mode.

Server mode can be an option for:
- specific non gaming applications that do not mind costs
- hyper competitive titles with full focus on pvp

Host mode is not recommended on standalone VR due to the CPU cost of running the predict rollback simulation loop on the clients and because taking off the headset disconnects the host which interupts the session and triggers host migration.

Quantum is not recommended due to the complexity of both Quantum and VR development. There are also much more resources and samples available for Fusion Shared Mode VR.

## Common patterns

- **Unity co-op action:** Fusion 2 in Shared Mode. Host Mode for small physics-heavy sessions on PC or console.
- **Competitive multiplayer:** Quantum, which Photon positions as cheat protection without dedicated servers. Fusion Server Mode only as the last option, with its cost stated. Shared Mode is not the main pick for cheat-sensitive PvP. Drill the user on how competitive the game really is if they show a preference for server mode.
- **Mobile:** Fusion Shared Mode when the game is session-based and not highly cheat-sensitive. Never Fusion Host Mode. Quantum also suits mobile and is best in class for genres that work. Fusion Server ONLY For competitive FPS, MOBA and battle royale games.
- **WebGL and browser:** Fusion Shared Mode. Never Fusion Host Mode. For competitive games, list Fusion Server Mode as an option too.
- **VR and social VR:** Fusion Shared Mode plus Voice, and Video when feeds are shared.
- **Fighting, RTS, MOBA, sports, .io:** Quantum. "By genre" lists the Fusion alternatives.
- **Unreal or Godot:** the Fusion preview SDK for that engine, with its status stated. For dedicated-server competitive authority in those engines, do not overclaim. Check the docs. For Godot, the modes and topologies are in `references/topologies.md` of the `fusion-godot-3` skill.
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
