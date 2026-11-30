---
title: Fusion Update Loop
url: https://doc.photonengine.com/fusion/v2/concepts-and-patterns/fusion-update-loop
product: fusion
version: v2
language: en-us
description: "The execution loops for Fusion can be broken down into three main loops: The following sections will present these three loops and the order in which"
timestamp: 2026-06-11
---

# Fusion Update Loop

## Overview

The execution loops for Fusion can be broken down into three main loops:

1. the Resimulation Loop;
2. the Forward Loop; and,
3. the Render Loop.

The following sections will present these three loops and the order in which scripts & callbacks are called in them.

- `INT`: Callbacks marked as `INT` are used internally by Fusion and are only included for
- `CB`: Callbacks marked as `CB` are available to the user and can be hooked into by implementing the associated interface in scripts inheriting from `NetworkBehaviour`.

## Fusion Initialization

When Fusion is first started, the `NetworkRunner` looks for all components implementing `INetworkRunnerCallbacks` on the same object as the Runner. If none can be detected in `Awake()` another attempt will be done during the Fusion Update Loop, or -in the rare case the runner is immediately destroyed- during the Shutdown Handling to exit gracefully.

Scripts implementing `INetworkRunnerCallbacks` and not located on the same object or hierarchy level as the `NetworkRunner`, need to register themselves at a later point with the `NetworkRunner` by calling `NetworkRunner.AddCallbacks()` after the Runner has been successfully initialized.

![NetworkRunner Initialization](https://doc.photonengine.com/docs/img/fusion/manual/script-execution-order/execution-order-networkrunner-init.png)

*NetworkRunner Initialization*

## Fusion Update Loop

The core of the Fusion simulation is handled by the Resimulation and Forward loops. Prior to their execution Unity's own **Fixed**Update() methods are executed.

There can be 0, 1 or multiple **Fixed**Update steps due to how the Unity player loop works. After that, the Fusion Update Loop starts. The Fusion Update Loop is made of the following execution steps:

1. the callbacks registered with the `NetworkRunner` are executed.
2. the Resimulation Loop runs.
3. the Forward Loop runs.
4. the Interest Management is updated.
5. the Shutdown Handling is triggered if `NetworkRunner.Shutdown()` was called in `FixedUpdateNetwork()` during the Resimulation or Forward loop.

### Update Loop Start

![Fusion Update Loop Start](https://doc.photonengine.com/docs/img/fusion/v2/manual/fusion-update-loop/execution-order-fusion-loop-start.png)

*Fusion Update Loop Start*

### Resimulation Loop

> **Info**
> 
> The Resimulation Loop only runs in `ServerMode` and `HostMode`

The Resimulation Loop reconciliates the local state with the latest state received from the Server or Host. It does so by resetting the network state to the most recent state received and _resimulating_ all the ticks from the most recent _server_ tick included in the _validated_ state up until the current predicted _local_ tick.

![The Fusion Resimulation Loop](https://doc.photonengine.com/docs/img/fusion/v2/manual/fusion-update-loop/execution-order-fusion-resimulation-loop.png)

*The Fusion Resimulation Loop*

### Forward Loop

> **Info**
> 
> The Forward Loop runs in **all** modes - including `SharedMode`

**In HostMode & ServerMode**

The Forward Loop simulates the next `predicted` ticks after the Resimulation Loop finished reconciling the current known `[Networked]` state.

**In SharedMode**

The Forward Loop is the only loop running the simulation; this covers the simulation for objects over which the local simulation has State Authority and the apply the state received for proxy objects.

![The Fusion Forward Loop](https://doc.photonengine.com/docs/img/fusion\v2/manual/fusion-update-loop/execution-order-fusion-forward-loop.png)

*The Fusion Forward Loop*

### Update Loop End

![Fusion Update Loop End](https://doc.photonengine.com/docs/img/fusion/v2/manual/fusion-update-loop/execution-order-fusion-loop-end.png)

*Fusion Update Loop End*

## Render Loop

The Render Loop is used for all things unrelated to gameplay or the gamestate. Its main purpose is to provide an entry for interpolation and visual feedback logic such as VFX and animation.

- __Before__ `Render()`, all of Unity's `Update()` methods are executed.
- __After__ `Render()`, all of Unity's `LateUpdate` methods are executed.

The Shutdown Handling is triggered if `NetworkRunner.Shutdown()` was called during the Render Loop.

![The Fusion Render Loop](https://doc.photonengine.com/docs/img/fusion/v2/manual/fusion-update-loop/execution-order-fusion-render-loop.png)

*The Fusion Render Loop*
