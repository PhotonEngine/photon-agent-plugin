---
title: Voice Chat
url: https://doc.photonengine.com/fusion/v2/concepts-and-patterns/voice-chat
product: fusion
version: v2
language: en-us
description: "Add voice chat to your Fusion 2 game: Fusion doesn't stream audio itself, so integrate Photon Voice for proximity and team voice tied to network objects."
timestamp: 2026-07-21
---

# Voice Chat

## Introduction

More and more games offer built-in Voice Chat. If your players interact in VR/AR, it is practically a must-have to be able to talk with one another.

Fusion is not built to transfer audio streams, instead another separate solution for voice chat needs to be used.

We provide a voice SDK called Photon Voice that can be used in tandem with Fusion.

## Photon Voice

Photon Voice is an SDK which makes it a breeze to add real time voice chat to games and multi-user applications. It supports all major platforms including XR devices and WebGL and allows cross-platform communication by default.

Photon Voice a completely separate SDK and can be used on its own, however it also comes with seamless support for Fusion. A Recorder component per client enables sending of a stream while the Speaker components get placed on Fusion NetworkedObjects to be positioned correctly by the engine.

### Getting Started

To integrate Voice into a Fusion project follow the guide on [how to integrate Photon Voice with Fusion](https://doc.photonengine.com/voice/current/getting-started/voice-for-fusion).

A general introduction to Photon Voice can be found [here](https://doc.photonengine.com/voice/current/getting-started/voice-intro).

## Demos & Samples

Small demos which showcase how to create a simple integrations between Fusion and Voice can be found on the [Voice For Fusion Samples page](https://doc.photonengine.com/voice/current/tutorials/fusion-samples).

There are several complete game samples which present a more in depth integration:

- [Quiz Network](../game-samples/fusion-quiz-network.md)
- [Fusion Impostor](../game-samples/fusion-impostor.md)
