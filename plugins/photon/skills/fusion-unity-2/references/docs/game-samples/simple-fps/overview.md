---
title: Overview
url: https://doc.photonengine.com/fusion/v2/game-samples/simple-fps/overview
product: fusion
version: v2
language: en-us
description: Simple FPS is a beginner-friendly first-person shooter sample for Fusion 2 with deathmatch, hitscan weapons, client-side prediction, and lag compensation.
timestamp: 2026-10-13
---

# Overview

The **Simple FPS** game is a first-person shooter designed to provide an entry-level game sample with a straightforward code structure. Its primary focus is to serve as a learning resource for beginners and developers interested in creating their own first-person shooter games.

> **Info**
> 
> This is the Fusion version of Simple FPS which is recommended for competitive FPS on PC and consoles. For casual or mobile FPS games the [Quantum version](https://doc.photonengine.com/quantum/current/game-samples/quantum-simple-fps/overview) is recommended

The gameplay revolves around intense deathmatch battles, where players engage in fast-paced combat within a realistic warehouse environment. With its simplistic design and clear code organization, the **Simple FPS** game offers an accessible starting point for understanding the fundamentals of creating multiplayer games with Fusion.

![Simple FPS](https://doc.photonengine.com/docs/img/fusion/samples/simple-fps/overview.jpg)

*Simple FPS*

## Features

- First-person shooter set in a warehouse environment.
- Deathmatch mode: Players respawn after a short time after death. The player with the most kills wins.
- Three hitscan weapons: Pistol, automatic rifle, and shotgun.
- Weapon and health pickups available throughout the map.
- Double Damage boost that lasts for 30 seconds during the match's final phase.
- Beginner-friendly code structure, facilitating ease of understanding and modification.
- Simple kinematic character controller ([Simple KCC](../../addons/simple-kcc.md)) for player movement.
- Photon Menu integration.

The **Simple FPS** also uses Client Side Prediction and Lag Compensation.

- **Client Side Prediction** is a popular multiplayer architecture in which clients use their own inputs to predict their movement before receiving confirmation from the server. This allows the gameplay to feel snappy and hides latency.
- **Lag Compensation** allows the server to temporarily view the world from each client's perspective and decide if players were in fact in a position to take shots.

## Dedicated Server Setup

By default, the project runs in a Client-Host architecture. With just a few adjustments, you can also deploy it as a Dedicated Server. To help you get started, we’ve partnered with Hathora and provided a sample implementation using their cloud service. For more information, see the [Fusion Simple FPS - Hathora](https://github.com/hathora/fusion-simple-fps-hathora) project.

## Third Party Assets

The **Simple FPS** sample is built around several third party assets:

- [Adventure Character](https://assetstore.unity.com/packages/3d/characters/humanoids/humans/adventure-character-201384) and [Animated Hands with Weapons Pack](https://assetstore.unity.com/packages/3d/characters/animated-hands-with-weapons-pack-132915) by [Maksim Bugrimov](https://assetstore.unity.com/publishers/6845)
- [Mobility Pro](https://mocaponline.com/products/mobility), [Pistol Pro](https://mocaponline.com/products/pistol) and [Rifle Pro](https://mocaponline.com/products/rifle) animation packs by [MoCap Online](https://mocaponline.com/)
- [Factory/Warehouse Interior Modular Pack](https://assetstore.unity.com/packages/3d/environments/industrial/factory-warehouse-interior-modular-pack-224512) by [Cybernetic Walrus](https://www.cyberneticwalrus.com)
- [General Purpose Industrial Containers Pack](https://assetstore.unity.com/packages/3d/props/industrial/general-purpose-industrial-containers-pack-245949) by [zadddd4444](https://assetstore.unity.com/publishers/67463)
- [Impacts and Muzzle Flashes](https://assetstore.unity.com/packages/vfx/particles/impacts-and-muzzle-flashes-57010) by [kripto289](https://assetstore.unity.com/publishers/5224)
- [Pro Sound Collection](https://assetstore.unity.com/packages/audio/sound-fx/pro-sound-collection-50235) by [Gamemaster Audio](https://www.gamemasteraudio.com/)
- [Barlow](https://github.com/jpt/barlow) font by [Jeremy Tribby](https://tribby.com/) under [SIL Open Font License 1.1](https://openfontlicense.org)
- [Roboto Mono](https://github.com/googlefonts/robotomono) font by Google under [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)

> **Warning**
> 
> The [Photon License Terms](https://www.photonengine.com/terms/licenseterms) do not cover the assets of the sample.
> Models, animations, effects and sounds in `Assets/3rdParty` are for internal development only, any other use needs a license from their copyright owner.
