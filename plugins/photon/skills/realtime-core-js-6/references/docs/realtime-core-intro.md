---
title: Realtime Core Intro
url: https://doc.photonengine.com/realtime-core/v6/realtime-core-intro
product: realtime-core
version: v6
language: en-us
description: "Photon Realtime Core is a modern C++20 multiplayer client SDK for matchmaking and message transport: connect to the Photon Cloud, join rooms, exchange events."
timestamp: 2026-11-18
---

# Realtime Core Intro

## Overview

Realtime Core is a modern C++20 client-side SDK and the base layer for higher level Photon network solutions.
It focuses on matchmaking and message transport: connect to the Photon Cloud, match players into rooms and exchange messages via events.

> **Info: Start With a Higher Level SDK**
> 
> Realtime Core is the low-level foundation of all Photon's higher level SDKs, supporting them with its battle proven matchmaking and data transport capabilities backed by the Photon Cloud.
> 
> For most cases, the recommendation instead is to use the feature-rich SDKs: [Fusion for Unity](https://doc.photonengine.com/fusion/current/getting-started/fusion-intro), [Quantum for Unity](https://doc.photonengine.com/quantum/current/quantum-intro), [Fusion for Unreal](https://doc.photonengine.com/fusion-unreal/current/fusion-intro), [Fusion for Godot](https://doc.photonengine.com/fusion-godot/current/fusion-intro) and [Fusion Core](https://doc.photonengine.com/fusion-core/current/fusion-core-intro) for custom C++ engine integrations.
> 
> Use Realtime Core directly only in the rare case in which just matchmaking and message transport are needed or when the goal is building a customer synchronization layer on top of it.

Realtime Core is cross platform and runs on desktop, mobile, web and console targets.
It also ships with a flat C API, a C# wrapper and a JavaScript package for browsers and Node.js, so the same client core can be used outside of C++.

The single user-facing entry point is `RealtimeClient`.
You create one instance, keep it serviced and await its asynchronous operations.
In C++ you drive it with `Service()` from your game loop and `co_await` (or poll) each operation, in JavaScript a timer services the client and each operation returns a promise.

The C++ API rests on four design pillars: coroutine-based asynchronous operations built on `Task` and `Result`, callback delivery through `Broadcaster` subscriptions, UTF-8 strings throughout and error handling that does not require exceptions.

## Where to Go Next

- [**Download Realtime Core SDK**](https://doc.photonengine.com/realtime-core/v6/getting-started/sdk-download): Get the SDK, headers and libraries
- [**Quick Start Guide**](https://doc.photonengine.com/realtime-core/v6/getting-started/quick-start-guide): Build a minimal integration from scratch


## Feature Overview

| Feature Area | Description | Manual Page |
| --- | --- | --- |
| Connection and regions | Connect to the Photon Cloud and choose the region to play in. | [Connection and Regions](https://doc.photonengine.com/realtime-core/v6/manual/connection-and-regions) |
| Authentication | Identify users and integrate platform or custom authentication providers. | [Authentication](https://doc.photonengine.com/realtime-core/v6/manual/authentication) |
| Lobbies and matchmaking | List rooms and match players randomly or by filter, including the SQL lobby. | [Lobbies and Matchmaking](https://doc.photonengine.com/realtime-core/v6/manual/lobbies-and-matchmaking), [SQL Lobby Matchmaking](https://doc.photonengine.com/realtime-core/v6/manual/sql-lobby-matchmaking) |
| Rooms and players | Create, join and manage rooms and the players inside them. | [Rooms and Players](https://doc.photonengine.com/realtime-core/v6/manual/rooms-and-players) |
| Properties | Share key-value data on rooms and players. | [Custom Properties](https://doc.photonengine.com/realtime-core/v6/manual/custom-properties) |
| Custom events | Send game messages to other players, with targeting and caching. | [Custom Events](https://doc.photonengine.com/realtime-core/v6/manual/events/custom-events) |
| Structured payloads | Send self-describing event payloads, including your own custom types. | [Structured Payloads](https://doc.photonengine.com/realtime-core/v6/manual/events/structured-payloads) |
| Direct messaging | Exchange peer-to-peer messages with optional server relay fallback. | [Direct Messaging](https://doc.photonengine.com/realtime-core/v6/manual/direct-messaging) |
| Friends | Look up where friends are playing. | [Friends](https://doc.photonengine.com/realtime-core/v6/manual/friends) |
| Statistics | Inspect connection quality and traffic counters. | [Statistics](https://doc.photonengine.com/realtime-core/v6/manual/statistics) |
| Logging | Route SDK logs into your own logging system. | [Logging](https://doc.photonengine.com/realtime-core/v6/manual/logging) |


## Language Wrappers

Realtime Core ships with a pure C API, a language wrapper for C# and a JavaScript/TypeScript package.

The [C API](https://doc.photonengine.com/realtime-core/v6/bindings/c-api) is the flat C ABI the C# wrapper is built on, and it is also the binding to use from C itself or from any language with a foreign-function interface.

The [JavaScript/TypeScript API](https://doc.photonengine.com/realtime-core/v6/bindings/javascript-typescript-api) is the npm package `@photonengine/realtime-core` for JavaScript and TypeScript, in browsers and Node.js.
It is the same client core compiled to WebAssembly, with a promise-based TypeScript API that binds the C++ `RealtimeClient` directly rather than through the C API.

Every tabbed code sample in this manual has a **C** and a **JavaScript** tab beside its C++ tab.

## Requirements

Building against the C++ libraries requires a C++20 toolchain.
The [SDK Download](https://doc.photonengine.com/realtime-core/v6/getting-started/sdk-download) page lists the supported platforms and compilers.
The JavaScript/TypeScript package runs in the browser and in Node.js 22 or later, see [JavaScript/TypeScript API](https://doc.photonengine.com/realtime-core/v6/bindings/javascript-typescript-api#install).

You also need a Photon account and an App Id created in the [Photon Dashboard](https://dashboard.photonengine.com).
