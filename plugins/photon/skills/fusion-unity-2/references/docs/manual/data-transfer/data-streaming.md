---
title: Data Streaming
url: https://doc.photonengine.com/fusion/v2/manual/data-transfer/data-streaming
product: fusion
version: v2
language: en-us
description: Sometimes it is necessary to send large amounts of data over the network, such as when synchronizing a player-built map. Neither Networked Properties
timestamp: 2026-11-10
---

# Data Streaming

> **Note**
> 
> From Fusion 2.1 it is also possible to use [Reliable Large Data RPCs](rpcs.md#reliable-large-data).

Sometimes it is necessary to send large amounts of data over the network, such as when synchronizing a player-built map. Neither Networked Properties nor Remote Procedure Calls (RPCs)—which should generally not be used to transmit large payloads—are well suited to this task, and that's where Fusion's data streaming API comes in.

The `NetworkRunner`'s `SendReliableDataToPlayer` and `SendReliableDataToServer` methods can be used to send large byte arrays:

```csharp
// Large data that needs to be sent
byte[] largeData = new byte [10000];

// Provide 4 numbers as a unique key for the data
var key = ReliableKey.FromInts(42, 0, 0, 0);

// Use in shared mode or as the server/host to send data to players
runner.SendReliableDataToPlayer(playerRef, key, largeData);

// Use as a client to send data to the server/host
runner.SendReliableDataToServer(key, largeData);
```

Under the hood, this data will be split into multiple fragments which are then streamed to the server/target client and reassembled.

Data streaming is sent separately from state changes and RPCs, so it does not use the limited space of each regular send described in [Bandwidth Limits and Best Practices](bandwidth-limits.md).
A transfer still adds a packet to each send while it runs, so only send what you need.

Once the full data is received, the `INetworkRunnerCallbacks.OnReliableDataReceived` callback is invoked. A separate callback is provided to track the status of the data transfer:

```csharp
// Fusion 2.0.x
public void OnReliableDataReceived(NetworkRunner runner, PlayerRef player, ReliableKey key, ArraySegment<byte> data) { }

// From Fusion 2.1
public void OnReliableDataReceived(NetworkRunner runner, PlayerRef player, ReliableKey key, ReadOnlySpan<byte> data) { }

public void OnReliableDataProgress(NetworkRunner runner, PlayerRef player, ReliableKey key, float progress) { }    
```

It's possible to stream multiple sets of data in parallel, and each one is identified by a `key` consisting of 16 bytes (created from four `int`s or two `ulong`s).

The `key` can also be used to transmit metadata, such as which object should be responsible for processing the data on the receiving end. This may be necessary if multiple classes implement the `OnReliableDataReceived` callback with each one only being interested in a subset of the types of data which are received.
