---
title: Overview
url: https://doc.photonengine.com/fusion-godot/v3-shared-authority/game-samples/fusion-starter/overview
product: fusion-godot
version: v3-shared-authority
language: en-us
description: "A ready-to-use Godot 4 multiplayer template: three mini-games with player spawning and movement already networked with Fusion. Download it and build on top."
timestamp: 2026-11-30
---

# Overview

![Fusion Starter](https://doc.photonengine.com/docs/img/fusion-godot/v3/game-samples/fusion-starter/FusionStarter.jpg)

- [**Download Package**](https://doc.photonengine.com/fusion-godot/v3-shared-authority/game-samples/fusion-starter/getting-started#download): Download the Fusion Starter sample Godot project
- [**Getting Started**](https://doc.photonengine.com/fusion-godot/v3-shared-authority/game-samples/fusion-starter/getting-started): Step-by-step guide to explore the sample gameplay and online modes


**Fusion Starter** is a beginner-friendly sample project for learning Fusion networking in Godot. Jump straight into three playable mini-games, each focused on a different genre:

- [Third Person Character](https://doc.photonengine.com/fusion-godot/v3-shared-authority/game-samples/fusion-starter/project-architecture#third-person-character) - move and interact in a shared 3D world
- [Platformer](https://doc.photonengine.com/fusion-godot/v3-shared-authority/game-samples/fusion-starter/project-architecture#platformer) - race other players to collect coins
- [Shooter](https://doc.photonengine.com/fusion-godot/v3-shared-authority/game-samples/fusion-starter/project-architecture#shooter) - battle it out in a quick FPS arena

![Starter Overview](https://doc.photonengine.com/docs/img/fusion-godot/v3/game-samples/fusion-starter/FusionStarterOverview.jpg)

Every example is self-contained and beginner-friendly, showcasing Fusion best practices with thoroughly commented scripts. Whether you are exploring networked multiplayer for the first time or looking for a reference project, Fusion Starter gives you a solid starting point to learn from and build on.

![Platformer Screenshot](https://doc.photonengine.com/docs/img/fusion-godot/v3/game-samples/fusion-starter/Platformer.jpg)

<!-- TODO: Add itch.io web build embed when available -->


## Technical Highlights and Features

* Smooth networked character movement using `CharacterBody3D` and [`FusionSharedReplicator`](https://doc.photonengine.com/fusion-godot/v3-shared-authority/manual/replication)
* Automatic state synchronization via [property replication](https://doc.photonengine.com/fusion-godot/v3-shared-authority/manual/replication)
* [RPCs](https://doc.photonengine.com/fusion-godot/v3-shared-authority/manual/rpcs/basics) for visual effects, damage and game events
* Networked object spawning via [`FusionSpawner`](https://doc.photonengine.com/fusion-godot/v3-shared-authority/manual/spawning)
* Complete game loop with scoring and win conditions (Platformer and Shooter)
* Simple connection menu for quick multiplayer start
* Gamepad support alongside keyboard and mouse input

## Also Available for Unity

This sample has Unity counterparts built with different Photon networking SDKs:

- [Fusion Starter for Unity](https://doc.photonengine.com/fusion/v2/game-samples/fusion-starter/overview) - available in Client-Host and Shared-Authority versions
- [Quantum Starter](https://doc.photonengine.com/quantum/v3/game-samples/starter/overview) - deterministic networking version

## 3rd Party Assets

The Fusion Starter sample is built around several awesome third party assets:

- [Starter Kit 3D Platformer](https://github.com/KenneyNL/Starter-Kit-3D-Platformer) by [Kenney](https://www.kenney.nl/) under [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/)
- [Starter Kit FPS](https://github.com/KenneyNL/Starter-Kit-FPS) by [Kenney](https://www.kenney.nl/) under [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/)
- [Impact Sounds](https://kenney.nl/assets/impact-sounds) by [Kenney](https://www.kenney.nl/) under [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/)
- [Prototype Textures](https://www.kenney.nl/assets/prototype-textures) by [Kenney](https://www.kenney.nl/) under [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/)
- [Character Animations](https://www.kaylousberg.com/game-assets/character-animations) by [Kay Lousberg](https://www.kaylousberg.com/) under [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/)
- [Prototype Bits](https://www.kaylousberg.com/game-assets/prototype-bits) by [Kay Lousberg](https://www.kaylousberg.com/) under [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/)
- [Ultimate Monsters](https://quaternius.com/packs/ultimatemonsters.html) by [Quaternius](https://quaternius.com/) under [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/)
- [Universal Animation Library](https://quaternius.com/packs/universalanimationlibrary.html) by [Quaternius](https://quaternius.com/) under [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/)
