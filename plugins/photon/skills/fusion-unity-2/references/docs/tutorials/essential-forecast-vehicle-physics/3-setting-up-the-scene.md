---
title: 3 - Setting Up the Scene
url: https://doc.photonengine.com/fusion/v2/tutorials/essential-forecast-vehicle-physics/3-setting-up-the-scene
product: fusion
version: v2
language: en-us
description: "Part 3 of the Essential Forecast Vehicle Physics tutorial for Fusion 2: add Prototype Runner and Prototype Network Start to the scene, auto-start Shared Mode."
timestamp: 2026-06-11
---

# 3 - Setting Up the Scene

## Overview

Part 3 explains how to set up the existing scene with prototyping components so that later we can add the car spawner.

## Setting Up the Scene

Start from the Unity scene with the vehicle. Right-click on the Hierarchy tab in Unity and select `Fusion > Scene > Setup Networking in Scene`.

![Add Networking](https://doc.photonengine.com/docs/img/fusion/v2/fusion-100/shared-mode/add-networking-menu.png)

*Add Networking*

This adds a `Prototype Runner` and a `Prototype Network Start` to the scene.

- `Prototype Runner` contains the `Network Runner` which is the core component running the Fusion simulation. The `Network Events` scripts allows you to quickly link up your own functions to a variety of network events such as players joining or leaving the session.
- `Prototype Network Start` is a prototyping component that contains a bootstrap GUI for quickly joining into a Fusion room.

As we are working specifically in Fusion Shared Mode we can adjust the settings on `Prototype Network Start` in order to launch directly into a Shared Mode game without having to select the option from the GUI. Find `Prototype Network Start` in the scene and change the following settings:

* Set `Start Mode` to `Automatic`
* Ensure `Auto Start As` is `Shared`

With that the scene setup is complete.

**Next: [Essential Forecast Vehicle Physics Tutorial 4 - Car Spawning](4-car-spawning.md)**
