---
title: Overview
url: https://doc.photonengine.com/fusion/v2/game-samples/casual-mmo/overview
product: fusion
version: v2
language: en-us
description: Casual MMO is an MMO game sample for Fusion 2 with 200+ players per session, distributed enemy AI, portals between sessions and an optional server plugin.
timestamp: 2026-11-13
---

# Overview

![](https://doc.photonengine.com/docs/img/fusion/v2/game-samples/casual-mmo/casual-mmo-banner.jpg)

- [**Download Page**](download.md): Download the Casual MMO sample Unity project
- [**Getting Started**](getting-started.md): Step-by-step guide to explore the sample gameplay and online modes
- [**Architecture**](architecture.md): Project structure and a code walkthrough of the key game systems


**Fusion Casual MMO** is an MMO (*Massively Multiplayer Online*) game sample with easygoing gameplay, designed for the Fusion [Shared Authority](../../manual/network-topologies.md#shared-authority) topology.
Take on the role of a brave knight, armed with your sword and a few abilities, and explore a world full of vicious orcs.
To keep the sample scope simple, there are no quests or quest system.
However, players can try to find three hidden Golden Chests as an optional objective.

This sample is designed to accommodate 200+ players in the same session.
By using [Portals](architecture.md#portals), players can be transferred to other sessions while retaining their progress.
Additional sessions can be connected to the original, creating an even larger, interconnected world.
The game distributes enemy AI calculations among the closest players, allowing for smooth scaling as the number of players increases.
Read more in the [Distributed Enemy Authority](architecture.md#distributed-enemy-authority) section.
Distant players and enemies are updated less often thanks to Send Priority, which cuts the network traffic of the sample by about 50%.
Read more in the [Send Priority](architecture.md#send-priority) section.

Fusion Shared Authority offers several advantages for MMO games, including simplified scaling with player count and reduced server costs since dedicated servers are not required.
However, it also has limitations regarding security and maintainability compared to dedicated servers.
This sample includes an example [Custom Server Plugin](server-plugin.md) that validates and controls important game logic such as damage, movement and object spawning.
The plugin demonstrates how to add a layer of server-side control to a Fusion Shared Authority game for enhanced security.
Using the custom plugin is completely optional.
Dedicated servers are still a great option, especially for more serious MMO games targeting PCs and consoles, see [Choose a Topology](../../fusion-choose.md).

![Gameplay](https://doc.photonengine.com/docs/img/fusion/v2/game-samples/casual-mmo/overview.jpg)

*Gameplay*

![Golden Chest](https://doc.photonengine.com/docs/img/fusion/v2/game-samples/casual-mmo/golden-chest.jpg)

*Golden Chest*

## Play Now

Jump right into the action!
Experience the full game instantly through our WebGL version - no downloads needed.
Gather your friends and colleagues for an epic multiplayer adventure directly in your browser.

[Fusion Casual MMO](https://itch.io/embed-upload/19637354?color=333333)

## Features

- Animated player character with three abilities: Melee Attack, Dash and Ultimate Ability
- Three types of enemies: Melee, Ranged and Dummy
- Environment featuring several distinct areas: Town, Woods, Wasteland and Dungeon
- Interactable objects: Chests, coin pickups and health pickups
- Simple player progression: Gain experience by defeating enemies and level up to boost stats
- Local and remote portals
- 200+ players in the same session, plus additional players in connected sessions through [Portals](architecture.md#portals)
- Distribution of enemy AI computation among players, see [Distributed Enemy Authority](architecture.md#distributed-enemy-authority)
- Lower update rate of distant players and enemies, see [Send Priority](architecture.md#send-priority)
- Character movement powered by the [Simple KCC](../../addons/simple-kcc.md) addon
- Player and enemy behavior driven by the [Finite State Machine (FSM)](../../addons/fsm.md) addon
- Player AI and batch mode bot clients for large scale testing, see [Debugging and Testing](debugging-testing.md)
- Optional custom [server plugin](server-plugin.md) to validate and control key game aspects

## Third Party Assets

The **Fusion Casual MMO** sample is built using several third party assets:

- [Characters: Adventurers](https://kaylousberg.com/game-assets/characters-adventurers) by [Kay Lousberg](https://kaylousberg.com) under [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/)
- [KayKit Prototype Bits](https://kaylousberg.itch.io/) by [Kay Lousberg](https://kaylousberg.com) under [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/)
- [Ultimate Monsters](https://quaternius.com/packs/ultimatemonsters.html) by [Quaternius](https://quaternius.com/index.html) under [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/)
- [3D Game Kit](https://assetstore.unity.com/packages/templates/tutorials/unity-learn-3d-game-kit-115747) by Unity under [Unity Companion License](https://unity.com/de/legal/licenses/unity-companion-license)
- [Castle Kit](https://www.kenney.nl/assets/castle-kit), [Mini Dungeon](https://www.kenney.nl/assets/mini-dungeon), [Survival Kit](https://www.kenney.nl/assets/survival-kit) and other packs by [Kenney](https://www.kenney.nl/) under [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/)
- [Starter Kit 3D Platformer](https://github.com/KenneyNL/Starter-Kit-3D-Platformer) and [Starter Kit FPS](https://github.com/KenneyNL/Starter-Kit-FPS) by [Kenney](https://www.kenney.nl/) under [MIT License](https://opensource.org/license/mit)
- [Aoboshi One](https://github.com/matsuba723/Aoboshi) font by The Aoboshi Font Project Authors under [SIL Open Font License 1.1](https://openfontlicense.org)

Please read the [UCL license terms](https://unity.com/de/legal/licenses/unity-companion-license) carefully before downloading and using these assets.
