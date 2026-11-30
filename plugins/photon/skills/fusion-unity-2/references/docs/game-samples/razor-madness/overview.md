---
title: Overview
url: https://doc.photonengine.com/fusion/v2/game-samples/razor-madness/overview
product: fusion
version: v2
language: en-us
description: "Razor Madness is a beginner Fusion 2 sample: a 2D platformer race for up to 10 players in Client Host mode with predicted physics and networked saw blades."
timestamp: 2026-10-13
---

# Overview

# Razor Madness

- [**Download Page**](download.md): Download the Razor Madness Unity project
- [**Getting Started**](getting-started.md): Step-by-step guide to run the sample in the editor and online
- [**Architecture**](architecture.md): Project structure and a code walkthrough of the key game systems


**Razor Madness** is a fast paced 2D platformer race for up to 10 players built with Fusion 2 in [Client Host](../../manual/network-topologies.md#client-host) mode.
Players warm up in a lobby level, then race through five levels with saw blades and lava, and the first three players across the finish line of each level make the podium.
The character is a client-side [predicted](../../concepts-and-patterns/network-simulation-loop.md#prediction) 2D rigidbody with wall jumps, coyote time and jump buffering, which keeps the movement precise and responsive.
It is a beginner sample for developers who want to see predicted physics, tick based input and networked hazards in a small 2D project.

![Rotating saw blades in one of the race levels](https://doc.photonengine.com/docs/img/fusion/v2/game-samples/razor-madness/razor-madness-gameplay.jpg)

*Rotating saw blades in one of the race levels*

## Features

- Race through five levels, the first three players across the finish line make the podium
- Lobby level where players warm up until the host starts the race
- Wall sliding, wall jumps, coyote time and jump buffering for a responsive platformer feel
- Fixed, moving and rotating saw blades and lava as kill zones, with respawn at the level start
- Spectator camera that follows the other players after finishing
- Client-side predicted 2D rigidbody movement with the [Physics Addon](../../addons/physics-addon-2.1.md)
- Countdown, level timer, respawn, coyote time and jump buffer driven by `TickTimer`s, see [TickTimer](../../manual/fusion-types/ticktimer.md)
- Level loading through a custom `NetworkSceneManagerDefault` with a loading screen, see [Scene Loading](../../manual/scene-loading.md)

## Third Party Assets

The **Razor Madness** levels are built from a third party tile set:

- [Generic Dungeon Pack](https://bakudas.itch.io/generic-dungeon-pack) by Anokolisa.
- [Rocky Roads](https://essssam.itch.io/rocky-roads) by Essssam.
- [Platform/Metroidvania Pixel Art Asset Pack](https://o-lobster.itch.io/platformmetroidvania-pixel-art-asset-pack) by o_lobster.

> **Warning**
> 
> The sample license in `Assets/License.txt` does not cover the assets of the sample.
> Sprites, sounds, fonts and other assets are for internal development only, any other use needs a license from their copyright owner.
