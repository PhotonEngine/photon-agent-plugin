---
title: Overview
url: https://doc.photonengine.com/fusion/v2/game-samples/fusion-starter/overview
product: fusion
version: v2
language: en-us
description: Fusion Starter is a beginner game sample for Fusion 2 with three small examples, Third Person Character, Platformer and Shooter, playable in the browser.
---

# Overview

![](https://doc.photonengine.com/docs/img/fusion/v2/game-samples/fusion-starter/fusion-starter-banner.jpg)

- [**Download Page**](download.md): Download the Fusion Starter Unity project
- [**Getting Started**](getting-started.md): Step-by-step guide to run the sample in the editor and online
- [**Architecture**](architecture-shared-authority.md): Project structure and a code walkthrough of the key game systems


**Fusion Starter** is an entry-level game sample for testing and learning Fusion and for playing multiplayer with friends and colleagues.
It consists of three small independent examples, `Third Person Character`, `Platformer` and `Shooter`.
The sample is aimed at beginners who have finished a Fusion tutorial and want to see Fusion best practices in a small project.
All scripts are commented.

The sample ships as two Unity projects, a Shared Authority project where every client controls its own player and a Client Host project with client-side prediction and lag compensation, see [Download](download.md).


![Platformer example](https://doc.photonengine.com/docs/img/fusion/v2/game-samples/fusion-starter/platformer.jpg)

*Platformer example*

![Shooter example](https://doc.photonengine.com/docs/img/fusion/v2/game-samples/fusion-starter/shooter.jpg)

*Shooter example*

## Play Now

Play the WebGL build of the Shared Authority project below.
To play together, everyone enters the same room name.

[Fusion Starter](https://itch.io/embed-upload/19084833?color=333333)

## Features

The **Fusion Starter** sample presents the following features:

- Third person character with walk, sprint and jump
- Platformer game loop: collect 10 refreshing coins, cross falling platforms and reach the flag to win the round
- Shooter game loop: shoot flying chickens and other players with hitscan weapon, become the best hunter and respawn after dying
- Character movement with the [Simple KCC](../../addons/simple-kcc.md) addon and animations driven by the networked character state
- Main menu and in-game menu with nickname and room name
- In-game UI with player nicknames, score counters and health display
- Session start through the [Network Runner](../../manual/network-runner.md) with a session property per example
- [Networked Properties](../../manual/data-transfer/networked-properties.md) and [Change Detection](../../manual/data-transfer/change-detection.md) with `OnChangedRender`
- Local hit decisions and coin collection confirmed through targeted RPCs in the Shared Authority project, see [RPCs](../../manual/data-transfer/rpcs.md)
- Input System package with keyboard and mouse, gamepad and on-screen touch controls

- [Lag Compensation](../../manual/advanced/lag-compensation.md) and client-side prediction with a network input struct in the Client Host project, see [Client-Server Player Input](../../manual/input/player-input.md)


## Third Party Assets

The **Fusion Starter** sample uses the following third party assets:

- [Starter Assets: Character Controllers | URP](https://assetstore.unity.com/packages/essentials/starter-assets-character-controllers-urp-267961) by Unity under the [Unity Companion License](https://unity.com/de/legal/licenses/unity-companion-license)
- [Starter Kit 3D Platformer](https://github.com/KenneyNL/Starter-Kit-3D-Platformer) by [Kenney](https://www.kenney.nl/) under the [MIT License](https://opensource.org/license/mit)
- [Starter Kit FPS](https://github.com/KenneyNL/Starter-Kit-FPS) by [Kenney](https://www.kenney.nl/) under the [MIT License](https://opensource.org/license/mit)
- [Board Game Icons](https://www.kenney.nl/) by [Kenney](https://www.kenney.nl/) under the [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/)
- [KayKit Prototype Bits](https://kaylousberg.itch.io/) by [Kay Lousberg](https://www.kaylousberg.com) under the [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/)
- [Ultimate Monsters](https://quaternius.com/packs/ultimatemonsters.html) by [Quaternius](https://quaternius.com/index.html) under the [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/)

Please read the [UCL license terms](https://unity.com/de/legal/licenses/unity-companion-license) carefully before downloading and using the Starter Assets.
