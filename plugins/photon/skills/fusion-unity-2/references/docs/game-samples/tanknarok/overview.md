---
title: Overview
url: https://doc.photonengine.com/fusion/v2/game-samples/tanknarok/overview
product: fusion
version: v2
language: en-us
description: Tanknarok is a multiplayer arena-style tank game for up to 4 players. Compete with friends in fast-paced rounds where the last tank standing scores a
timestamp: 2026-08-04
---

# Overview

![](https://doc.photonengine.com/docs/img/fusion/samples/fusion-tanknarok-new/tanknarok-intro.png)

# Tanknarok

- [**Download Package**](getting-started.md#download): Download the Tanknarok game sample Unity project
- [**Getting Started**](getting-started.md): Step-by-step guide to explore the sample gameplay and online modes


**Tanknarok** is a multiplayer arena-style tank game for up to 4 players. Compete with friends in fast-paced rounds where the last tank standing scores a point and the first player to reach 3 points wins the match.
The sample demonstrates a complete game loop including lobby, ready-up, countdown, multi-round gameplay, scoring, and victory screens, as well as networked projectiles using an implementation of the Projectile Data Buffer concept from the [Projectiles Essentials](../../technical-samples/projectiles-essentials.md#d-projectile-data-buffer) sample.

**Tanknarok** is available for both **Host Mode** and **Shared Mode** as separate projects. Downloads for both versions can be found on the [Getting Started](getting-started.md#download) page.


The gameplay, audio and graphics were originally provided by [Polyblock Studios](https://www.polyblockstudio.com/) and the sample has been rebuilt from the ground up for Photon Fusion 2.

## Screenshots

![](https://doc.photonengine.com/docs/img/fusion/samples/tanknarok/tanknarok-screen1.jpg)

![](https://doc.photonengine.com/docs/img/fusion/samples/tanknarok/tanknarok-screen2.jpg)

![](https://doc.photonengine.com/docs/img/fusion/samples/tanknarok/tanknarok-screen3.jpg)

![](https://doc.photonengine.com/docs/img/fusion/samples/tanknarok/tanknarok-screen4.jpg)

## Technical Highlights and Features

- Bandwidth-optimized projectiles stored as structs instead of NetworkObjects
- Object pooling for visual effects and UI elements via `LocalObjectPool`
- Complete game loop: lobby, ready-up, countdown, gameplay, scoring, and victory
- Level hazards including rotating turrets with laser beams and destructible environment objects
- Powerup pickup system for new weapons and health restoration
- Touch input support for mobile platforms

## 3rd Party Assets

The gameplay logic, audio and graphics for this sample were originally provided by [Polyblock Studios](https://www.polyblockstudio.com/).
