---
title: Overview
url: https://doc.photonengine.com/fusion/v2/game-samples/asteroids/overview
product: fusion
version: v2
language: en-us
description: Asteroids is a beginner top-down arcade shooter sample for Fusion 2 for up to four players, with breaking asteroids, scores, lives and a timed round.
timestamp: 2026-10-14
---

# Overview

![](https://doc.photonengine.com/docs/img/fusion/v2/game-samples/fusion-asteroids/fusion-asteroids-banner.jpg)

- [**Download Page**](download.md): Download the Asteroids Unity project
- [**Getting Started**](getting-started.md): Step-by-step guide to run the sample in the editor and online
- [**Architecture**](architecture-shared-authority.md): Project structure and a code walkthrough of the key game systems


**Asteroids** is a top-down arcade shooter for up to four players.
Each player flies a spaceship, shoots asteroids that break into smaller fragments for points and has three lives.
The round ends when its timer runs out or every ship is out of lives.
It is a beginner sample for developers who completed the [Shared Mode Basics](../../tutorials/shared-mode-basics/overview.md) tutorial.

The sample ships as two separate Unity projects, one for [Client Host](../../manual/network-topologies.md#client-host) and one for [Shared Authority](../../manual/network-topologies.md#shared-authority), see the [Download](download.md) page.
The Client Host project suits developers who completed the [Host Mode Basics](../../tutorials/host-mode-basics/overview.md) tutorial.


![Gameplay](https://doc.photonengine.com/docs/img/fusion/v2/game-samples/fusion-asteroids/fusion-asteroids-gameplay.jpg)

*Gameplay*

## Features

- Complete game loop: menu, pre-game screen, a 180 second round, winner screen and return to the menu
- Big asteroids that break into three to five small asteroids when hit, 2 points for a big and 1 point for a small asteroid
- Three lives per spaceship, a respawn delay and a short shield after each spawn
- Projectiles stored as data in a networked array with local bullet visuals, see [Projectiles Essentials](../../technical-samples/projectiles-essentials.md#example-5-projectile-data-buffer-kinematic)
- Asteroid pooling with a custom `NetworkObjectProviderDefault`, see [NetworkObjectProvider](../../manual/advanced/network-object-provider.md#pooling)
- Master client authority over the asteroids and the game state, hit requests through RPCs and local hit prediction in the Shared Authority project, see [Shared Mode Master Client](../../manual/shared-mode-master-client.md) and [RPCs](../../manual/data-transfer/rpcs.md)

- Network input, client-side prediction and lag compensated hit detection in the Client Host project, see [Client-Server Player Input](../../manual/input/player-input.md) and [Lag Compensation](../../manual/advanced/lag-compensation.md)


## Third Party Assets

The **Asteroids** sample uses the following third party asset:

- [Exo 2](https://github.com/googlefonts/Exo-2.0) font by [Natanael Gama](http://www.ndiscovered.com) under the [SIL Open Font License 1.1](https://openfontlicense.org)
- [Boom 2](https://freesound.org/people/D.S.G./sounds/343452/) sound by [D.S.G.](https://freesound.org/people/D.S.G./) under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)
- [Retro, Laser Shot 01](https://freesound.org/people/LilMati/sounds/413057/) sound by [LilMati](https://freesound.org/people/LilMati/) under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)
- [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) sound pack by [rubberduck](https://opengameart.org/users/rubberduck) under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)
