---
title: Multi-Peer Mode
url: https://doc.photonengine.com/fusion/v2/manual/testing-and-tooling/multipeer
product: fusion
version: v2
language: en-us
description: "Run several independent NetworkRunners in one Unity Editor with Fusion Multi-Peer mode: test multiple clients without builds and control runner visibility."
timestamp: 2026-06-11
---

# Multi-Peer Mode

## Overview

Multi-Peer mode allows Fusion to instantiate multiple completely independent `NetworkRunner` instances with their own associated Fusion Simulation, Physics scene, Network Connection, and Scenes inside of a single Unity Editor instance.

Multi-peer mode can be enabled by selecting `Fusion > NetworkProjectConfig` from the top Unity Editor menu, and then setting `Peer Mode` to `Multiple`.

![Selecting Multi-Peer mode in NetworkProjectConfig.](https://doc.photonengine.com/docs/img/fusion/manual/multipeer-config-setting.png)

*Selecting Multi-Peer mode in NetworkProjectConfig.*

The ability to run multiple peers (`NetworkRunners`) in one Unity instance allows for:

- testing multiple clients in the editor, without needing to make multiple builds or run additional Unity editor instances.
- dedicated servers which can serve multiple Game Sessions from a single Unity instance.
- clients which can connect to multiple Game Sessions simultaneously.

## NetworkRunner Visibility

`NetworkRunner` visibility is only applicable to Multi-Peer mode. By default all peers are visible. When scenes are loaded or objects are spawned, they are registered with the `NetworkRunner`'s visibility system which automatically finds renderers, audio sources and any other components that constitute visibility to a given peer.

### RunnerEnableVisibility Component

__IMPORTANT:__ The `RunnerEnableVisibility` component must be added to the `NetworkRunner` GameObject/prefab in order to have visibility control. When this component is present on the NetworkRunner, all attached NetworkObjects (both spawned and scene `NetworkObjects`) and all regular `GameObjects` on the scene (Not instantiated) will be scanned for components which are considered to be cosmetic, and those components are added to a list associated with that runner. These items are then enabled and disabled by the `NetworkRunner.SetVisibility(bool)` method.

### GetVisible() and SetVisible(bool)

When running in Multi-Peer mode, `NetworkRunner.SetVisible(bool)` will enable and disable all rendering/audio/etc components which have been associated with that `NetworkRunner`. This allows devs to hide and show GameObjects associated with a runner, without affecting code execution of that runner.

### EnableOnSingleRunner Component

This component automatically adds a `RunnerVisibilityLink` component for each component listed in the `Components` field. These indicated components will be limited to a single enabled instance when running in Multi-Peer mode. This is particularly important for components which Unity intends to be singletons, such as `AudioListeners` and `EventSystems`.

![Runner Visibility Nodes.](https://doc.photonengine.com/docs/img/fusion/manual/multipeer-runner-visibility-nodes.png)

*Runner Visibility Nodes.*

> **Warning**
> 
> All runners are meant to be completely independent of one another. It is therefore strongly advised to avoid static variables and singletons for anything that affects simulation. While not always essential, Statics and Singletons will run into conflicts when running multiple NetworkRunner instances (which is the case when using Multi-Peer mode).

#### Preferred Runner

Selects which Runner peer type should be prioritized as visible when multiple `NetworkRunners` are active.

#### Components

The components currently flagged as single instance only. Any components here will be disabled on all but one peer.

### Network Runner Controls Window

The `Network Runner Controls` window can be opened through the `Tools > Fusion > Windows > Network Runner Controls` menu and provides tools for showing/hiding runners, as well as controlling which runners collect user input. There are also quick-access buttons for creating a new `FusionStats` overlay for any active runner.

![Network Runner Controls.](https://doc.photonengine.com/docs/img/fusion/v2/manual/multipeer-network-runner-controls.png)

*Network Runner Controls.*

Clicking a `NetworkRunner`'s name in the list will ping/select that `NetworkRunner` instance in the scene.

The `NetworkRunner.PlayerRef.PlayerId` is displayed next to the `NetworkRunner` name. If a `PlayerObject` has been assigned to the `NetworkRunner`, clicking this will ping/select that player GameObject in the scene.

## Multi-Peer Integration Example

- [Hathora](https://hathora.dev/docs/engines/unity/photon-simple-fps) with the Simple FPS sample
