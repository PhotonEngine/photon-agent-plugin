---
title: 6 - Where to go next
url: https://doc.photonengine.com/fusion/v2/tutorials/shared-mode-basics/6-where-to-go-next
product: fusion
version: v2
language: en-us
description: This tutorial series has covered several of the basic concepts used by Fusion, but there is a lot more under the hood. Fusion has components and featu
timestamp: 2026-09-30
---

# 6 - Where to go next

## Overview

This tutorial series has covered several of the basic concepts used by Fusion, but there is a lot more under the hood. Fusion has components and features to solve almost any network related problem multiplayer games run into, but not everything is relevant for all types of games.

After the fusion tutorial series the recommendation is to read the manual and dive into more samples. Some of the more advanced topics are listed below.

## Samples

There are various samples available for Fusion which are split into two categories:

- **Game Samples** focus on gameplay development. They generally showcase a particular core game loop.
- **Technical Samples** focus on technical implementation patterns involving Unity and Fusion for multiplayer game development.

Not all samples are compatible with Shared Mode. We recommend starting with the samples that are in shared mode such as:

- [Fusion Starter](../../game-samples/fusion-starter/overview.md)
- [Quiz Network](../../game-samples/fusion-quiz-network.md)
- [Fusion VR Shared](../../technical-samples/fusion-vr-shared.md).
- [Fusion Cooking Coop](../../game-samples/fusion-food.md)
- [Pirate Adventure](../../game-samples/pirate-adventure/overview.md)
- [Essential Forecast Vehicle Physics](../essential-forecast-vehicle-physics/overview.md)


## Area of Interest

In large world games with many players, network usage can be optimized by not sharing everything with everybody all the time.

Specifically, Fusion allows the game to assign several areas of interest for the player to exclude changes in network state occurring outside these areas.

[Read More](../../manual/advanced/interest-management.md)


## Prebuilt Components

So far we have only covered a few of the pre-built components that come with Fusion - specifically the `NetworkTransform`, but Fusion has more ready-to-use components available.

[Read More](../../manual/sync-components/addon-sync-components.md)
