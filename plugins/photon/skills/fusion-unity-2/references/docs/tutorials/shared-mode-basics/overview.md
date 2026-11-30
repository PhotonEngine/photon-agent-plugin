---
title: Overview
url: https://doc.photonengine.com/fusion/v2/tutorials/shared-mode-basics/overview
product: fusion
version: v2
language: en-us
description: "Start the Fusion 2 Shared Mode tutorial: learn the shared-authority topology and build your first Unity multiplayer game step by step, no server code required."
timestamp: 2026-07-21
---

# Overview

## Overview

Fusion Shared Mode Basics explain the initial steps required to start a Fusion project. A general understanding of Unity and C# is expected.

Fusion supports multiple network topologies.

- Server Mode: Dedicated server with public IP.
- Host Mode: One player is the host, all other players connect to them.
- Shared Mode: Cloud Room has `StateAuthority`.

[Read More about Topologies here](../../manual/network-topologies.md)

Which mode to choose is an important decision that you need to make early in development. The mode you choose will change the way you use Fusion and write multiplayer code on a fundamental level.

To decide which mode to use we recommend that you start with the [Quadrant](https://www.photonengine.com/slides/fusion#page-7) and pick the solution that best matches your game's genre.

This tutorial is for **Shared Mode**. For Server and Host Mode follow the [Host Mode Basics](../host-mode-basics/overview.md) tutorial instead.


## Table of Content

The tutorial is split up into 6 sections, each teaching different core concepts of Fusion.

- [**Getting Started**](1-getting-started.md): Project setup and App Id creation.


- [**Scene and Player**](2-scene-and-player.md): Setting up a networked scene, starting a networked session, creating a player object for each client.


- [**Movement and Camera**](3-movement-and-camera.md): Attach a camera to the player, player movement, jumping, handling button presses.


- [**Network Properties**](4-network-properties.md): Synchronize data over the network using Network Properties.


- [**RPCs (Remote Procedure Calls)**](5-remote-procedure-calls.md): Use RPCs to interact with other players


- [**Where to go next**](6-where-to-go-next.md): Next steps and useful links


A working version of the game created in the tutorial can be downloaded below.

## Download

<table><thead><th>Version</th><th>Release Date</th><th>Download</th></thead><tbody><tr><td>2.1.2</td><td>Sep 18, 2026</td><td><a href="https://downloads.photonengine.com/download/fusion/fusion-shared-basics-2.1.2.zip?pre=sp">Fusion Shared Basics 2.1.2</a></td></tr><tr><td>2.1.1</td><td>Jul 02, 2026</td><td><a href="https://downloads.photonengine.com/download/fusion/fusion-shared-basics-2.1.1.zip?pre=sp">Fusion Shared Basics 2.1.1</a></td></tr><tr><td>2.0.12</td><td>Mar 27, 2026</td><td><a href="https://downloads.photonengine.com/download/fusion/fusion-shared-basics-2.0.12.zip?pre=sp">Fusion Shared Basics 2.0.12</a></td></tr></tbody></table>
