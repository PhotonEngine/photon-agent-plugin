---
title: Fusion 2 Choose a Topology
url: https://doc.photonengine.com/fusion/v2/fusion-choose
product: fusion
version: v2
language: en-us
description: "Compare Fusion's Dedicated Server, Client Host and Shared Mode topologies - cheat protection, cost, mobile, WebGL - to pick the right mode for your Unity game."
timestamp: 2026-07-28
---

# Fusion 2 Choose a Topology

## Choosing the Right Network Topology

Fusion supports three fundamentally different network topologies with the same API, which affect the network communication, hosting requirements, costs, and the available features. Single player mode with no network connection is also supported.

The first step when starting with Fusion is to choose which mode to use.

The **Quadrant** provides a good starting point for deciding what mode is right for your application. For most types of games, there is a recommended mode. In the Quadrant, we have organized genres and popular titles by mode to guide you. Some genres fit more than one mode and, in some cases, we'd recommend <a href="https://doc.photonengine.com/quantum/current/quantum-intro" target="_blank">Quantum</a> instead of Fusion.

![](https://doc.photonengine.com/docs/img/quadrant-2.jpg)

## Quadrant Comparisons

In the Quadrant, four options are displayed:

- Fusion - Dedicated Server
- Fusion - Client Host
- Fusion - Shared Authority
- Quantum

These are compared over the following categories:

- Suggested Game Types: What type of games work well for this solution?
- Cheat Protection: How easy is it for players to cheat?
- Server Complexity: How complex is it to set up online capabilities for this solution?
- Mobile Quality: How well does this solution work for mobile games and applications?
- Cost Efficiency: How expensive is this solution?

Every project has its own needs, so it's important to compare and understand the differences between these choices and the frameworks available through Photon. Note, this documentation focuses solely on Photon Fusion, so if you want to read more about Photon Quantum, you can do so <a href="https://doc.photonengine.com/quantum/current/quantum-intro" target="_blank">here</a>.

### Suggested Game Types

Some game genres work better for different Fusion solutions than others.

- Fusion - Dedicated Server: competitive games with a lot of users often work well in Server Mode due to their stronger cheat protection.  Additionally, because the server has state authority over the game world, ones that require a persistence are good for this solution as well.
- Fusion - Client Host: Because of the more direct connection to the host server, games that utilize a lot of physics work well for this solution. Additionally, games with few players within a session (2-4), work well in this solution as well. Additionally, Player Hosted games are an ideal choice when developers prioritize convenience over cheating prevention and prefer not to manage dedicated servers, resulting in lower overall costs.
- Fusion - Shared: This solution is good for more casual games or those with a lot of players, especially applications in which players will enter and leave often since doing so will not disrupt gameplay.

Note, there is some overlap between the suggested game types with each of Fusion's solutions, so it's important to have a knowledgeable understanding of the differences between each of solution to see if it's the best one for the game being developed.

### Cheat Protection

Cheating players, capable of ruining any experience for players if left unchecked, are just an unfortunate reality of online gaming.  When it comes to cheating, Fusion's solutions have varying levels of protection by default:

- Fusion - Dedicated Server: Cheat protection is strong because the dedicated server has state authority over the game. If a player tries to cheat, the server can validate and prevent or react to a client who is trying to do so. When using `NetworkInput` and `NetworkedProperties` for the gameplay cheating that affects the gameplay state such as speed hacks, or adjusting variables via memory modification is impossible. The only possible cheats in a well-designed Server Mode game are aimbots (A program instead of a user provides inputs) or wall-hacks (can be limited with object interest).
- Fusion - Client Host: Because the host player also acts as the server, the same cheat protection applies for clients except the host. The host client, can cheat and modify any value and has access to full information.
- Fusion - Shared: Because players have State Authority over objects they control, cheating can occur without extra precautions being taken. This includes modifying any `NetworkedProperty` to any value or sending `RPCs` at any time and more.

### Server Complexity

When comparing Fusion's three solutions through this lens, using a Dedicated Server with Photon Fusion is really the only unique solution. Setting up a dedicated server requires the headless server version of the game to run on servers managed by the user in-house or a third party server hosting solution, which requires more setup and costs much more to operate.

### Mobile Quality

Mobile games with online multiplayer are popular but can be challenging due to mobile devices' limited capabilities and wireless connection.

- Fusion - Shared: **The recommended mode for mobile**. Due to Fusion's performance and speed, Shared Mode works well since the connection is to the cloud and not to other players directly. Shared Mode is also the only mode that does not need to run resimulations which in many cases reduces CPU usage.
- Fusion - Dedicated Server: Is expensive to operate due to additional third party hosting costs for the servers. Only recommended for high ARPU mobile titles.
- Fusion - Client Host: Host Mode is not recommended for mobile except for special use-cases. Because one of the players will also be acting as the server, having a poor connection can make this a difficult and unreliable solution for mobile. Mobile games also have the highest player quit rates which when the host quits the game will lead to a short break while migrating to a new host. On Mobile NAT Punchthrough success rates are lower than other platforms (mobile networks don't allow for this) which causes a lot of connections to be relayed over the cloud which adds additional latency.

### WebGL Builds

We strongly **recommend Shared Mode** on WebGL.

Using shared mode on WebGL provides much better latency than Host / Server because a direct connection to the cloud can be established. CPU usage is also much lower which is important due to WebGL running only on a single thread.

**Server and Host mode are not recommended** and by default disabled.

Though users can technically act as the server in WebGL builds, either through Dedicated Server or Client Host topologies, it is not recommended due to performance and networking limitations. Typically, WebGL runs on a single thread, which is suspended when the page is not in focus (background tab).  While this is fine for individual players, suspending the server of a session will affect all players in a match. Additionally, if a WebGL build acts as the server, it will always utilize a relay connection since direct connections are not supported for WebGL builds.

To enable Server / Host Mode on WebGL toggle "Enable ClientServer Modes in WebGL builds" in the `NetworkProjectConfig` to true.

### Cost Efficiency

The cost of using Photon solutions is comprised of two factors: concurrent users (CCU) and bandwidth.  CCU for all three Fusion solutions are the same.  Bandwidth costs is dependant upon how much information is being sent over the network by users. When using Shared Mode or Host mode with a relay server, bandwidth use becomes more of a factor to keep in mind although a well optimized Fusion game should not reach the free bandwidth limit. When using Server Mode, bandwidth pricing will depend more on the third party server provider. You can read more about the specifics of Fusion's pricing [here](https://www.photonengine.com/fusion/pricing).

## Network Topologies

Read more about Fusion's Dedicated Server, Client Host and Shared Authority [Network Topologies](manual/network-topologies.md)

## Where Next?

### Introduction

The start of the Fusion documentation is the [introduction](fusion-intro.md).

### Tutorials

You can get started with the tutorials. Both Dedicated Server and Client Host have the same programming approach, so are covered by a single tutorial:

- **[Shared Authority Basics Tutorial](tutorials/shared-mode-basics/1-getting-started.md)**
- **[Client Host / Dedicated Server Basics Tutorial](tutorials/host-mode-basics/1-getting-started.md)**

## Network Topologies

Read more about Fusion's Dedicated Server, Client Host and Shared Authority [Network Topologies](manual/network-topologies.md)
