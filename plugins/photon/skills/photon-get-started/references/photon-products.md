# Photon products and the Quadrant

Source: https://doc.photonengine.com/photon/current/photon-products (page dated 2026-09-24), retrieved 2026-11-26.

This is a digest. Engine support and early-access status change. Give the page date when you state them, and check the live page when you can. The interactive version of the Quadrant is at https://www.photonengine.com/quadrant

## The product family

- **Fusion** and **Quantum** are the multiplayer SDKs. They target mobile, PC, console, web and XR.
- **Voice** and **Chat** add communication next to a multiplayer SDK.
- **Realtime** is the low-level layer the other products build on.
- **PUN 2** is the legacy Unity product.

## The Quadrant: four topologies

Choose a topology by gameplay first, then by target platforms, then by the cost of live operations. Photon's own cost is the same for every topology. A dedicated server adds third-party server orchestration at extra cost.

The four are listed here with the dedicated server last, which matches the preference order in `selection-guide.md`. Photon's page lists them in a different order and does not rank them.

### Shared Authority: Fusion Shared Mode

- **How it works:** authority is shared between the clients, with optional logic on the cloud side.
- **Strengths:** runs on any platform, fits mobile and web, cost-effective. Anti-cheat and custom server-side plugins are available on Enterprise Cloud.
- **Weaknesses:** not suited to highly competitive or eSports games. Open to cheating.
- **Published example titles:** Peak, R.E.P.O., Polygun Arena, Ratchet & Clank: Ranger Rumble.

### Deterministic Predict/Rollback: Photon Quantum

- **How it works:** every client runs the same deterministic simulation, so only player inputs are sent, not object state.
- **Strengths:** runs on any platform, fits mobile and web, simple to operate, cost-effective, capable of frame-exact eSports, includes a bot SDK. Photon's page describes it as cheat-proof. Anti-cheat and custom server-side plugins are available on Enterprise Cloud.
- **Weaknesses:** every client has perfect information about the game state.
- **Published example titles:** Stumble Guys, No Rest for the Wicked, Lucky Defense, Windblown, World War Armies.

### Client Host: Fusion Host Mode

- **How it works:** one client acts as host. Connections are relayed.
- **Strengths:** cost-effective, easy to operate, capable of high gameplay quality.
- **Weaknesses:** unsuited to mobile because of unstable connections. Quality depends on the host and on relayed connections. Cheating is possible.
- **Published example titles:** Among Us 3D, Davigo.

### Dedicated Server: Fusion Server Mode

- **How it works:** a headless Unity build runs on a self-hosted server. Photon Cloud acts as relay.
- **Strengths:** the most performant option, fully customizable. Photon's page describes it as cheat-proof.
- **Weaknesses:** complex to operate, with high external orchestration cost. Problematic for free-to-play mobile and for web.
- **When to recommend:** last, and only under the conditions in the topology preference order of `selection-guide.md`.
- **Published example titles:** Prime Rush, Breachers.

## Fusion: high-performance state sync

Fusion offers these features across its topologies:

- **Forecast physics:** real-time interaction at far lower CPU cost than a full physics simulation.
- **Consistent game time:** high-precision time synchronized across clients.
- **Performance:** thousands of networked actors over hundreds of connections, with interest management.
- **State replication:** per-object consistency on Photon Cloud, area-of-interest management, optional server-side validation.
- **Remote rendering:** remote players and objects stay smooth under poor network conditions.
- **Custom server plugins in Shared Mode:** optional cloud-side validation, rules and security without dedicated servers, on Enterprise Cloud.

## Quantum: deterministic predict/rollback engine

- A deterministic stack for low-latency multiplayer games in Unity.
- Sends player inputs only, not continuous state updates.
- Separates game logic (the simulation) from rendering (the view), so the same inputs give the same result on every device.
- Predicts local actions at once and rolls back or re-simulates when a conflict appears.
- Uses a memory-aligned, pure C# ECS built for thousands of entities, including on mobile.
- Cheat protection comes from cross-client verification, optionally backed by a server-side plugin.

## Supported engines (page dated 2026-09-24)

| Product | Topologies | Status |
|---|---|---|
| Fusion for Unity | Shared, Client Host, Dedicated Server | Full |
| Fusion for Unreal | Shared | Early access |
| Fusion for Godot | Shared-Authority, Client-Server | Preview. Not for production use |
| Quantum | Deterministic predict/rollback | Unity |

## The other products

- **PUN 2 (Photon Unity Networking):** legacy state-sync product in maintenance mode. It receives fixes but no new features. Existing projects keep running. New projects should look at Fusion or Quantum.
- **Realtime:** low-level cross-platform networking API and SDK with rooms and lobbies, matchmaking, region selection, message relay and cloud webhooks. Fusion, Quantum, PUN 2, Voice and Chat build on it. Realtime Core 6 is its C++ generation, with a JavaScript and TypeScript package for browsers and Node.js. Code for that package belongs to the `realtime-core-js-6` skill.
- **Voice:** low-latency voice SDK and service using the Opus codec. It integrates on the server side with the voice moderation providers GGWP, Voice Patrol and ToxMod by Modulate.
- **Chat:** publish and subscribe chat with unlimited channels, messages across apps and rooms, text and private messages, typed message payloads, reliable delivery, encryption and per-channel message buffers. It works alone or with the other SDKs.

Video, Photon Server and Industries are not covered on this page. See `selection-guide.md`.

## Links

| Topic | Link |
|---|---|
| Fusion, choose a topology | https://doc.photonengine.com/fusion/current/fusion-choose |
| Fusion for Unity introduction | https://doc.photonengine.com/fusion/current/fusion-intro |
| Fusion for Unreal introduction | https://doc.photonengine.com/fusion-unreal/current/fusion-intro |
| Fusion for Godot | https://doc.photonengine.com/fusion-godot/ |
| Quantum introduction | https://doc.photonengine.com/quantum/current/quantum-intro |
| PUN introduction | https://doc.photonengine.com/pun/current/getting-started/pun-intro |
| Realtime introduction | https://doc.photonengine.com/realtime/current/getting-started/realtime-intro |
| Voice introduction | https://doc.photonengine.com/voice/current/getting-started/voice-intro |
| Chat introduction | https://doc.photonengine.com/chat/current/getting-started/chat-intro |
