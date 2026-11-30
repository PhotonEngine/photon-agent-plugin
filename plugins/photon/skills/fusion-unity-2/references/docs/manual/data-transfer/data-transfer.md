---
title: Data Transfer
url: https://doc.photonengine.com/fusion/v2/manual/data-transfer/data-transfer
product: fusion
version: v2
language: en-us
description: There are four ways of transporting data between Peers in Fusion.
timestamp: 2026-11-10
---

# Data Transfer

There are four ways of transporting data between Peers in Fusion.


- [**Networked Properties**](networked-properties.md): Properties of a `NetworkBehaviour` with the `[Networked]` attribute represent State, and will automatically replicate their values from the State Authority Peer to all other Peers.


- [**RPCs (Remote Procedure Calls)**](rpcs.md): Calling a `NetworkBehaviour`'s method which has the [Rpc] attribute will execute that method on other Peers in the Room.


- [**Data Streaming**](data-streaming.md): Large custom byte arrays can be sent via Fusion's data streaming API, which will automatically split the data into smaller fragments and reassemble them on the target Peer.


- [**Player Input**](../input/player-input.md): _(Only relevant to Client-Server Mode, not used in Shared Server Mode.)_ - Input collected every tick with the `INetworkRunnerCallbacks.OnInput` callback is replicated to the server. These inputs are stored in a buffer, and are used in each Tick Simulation. Inputs are acquired with the `GetInput` method inside of `FixedUpdateNetwork`, which returns the Inputs that were supplied by that Network Object's Input Authority.


![Primary Fusion mechanisms for transferring data between peers.](https://doc.photonengine.com/docs/img/fusion/v2/manual/data-transfer/data-transfer-methods.png)

*Primary Fusion mechanisms for transferring data between peers.*


- [**Bandwidth Limits and Best Practices**](bandwidth-limits.md): Each network send has a limited amount of space. Learn how many RPCs and other messages fit, why sending too many delays them and how to stay within the limits.
