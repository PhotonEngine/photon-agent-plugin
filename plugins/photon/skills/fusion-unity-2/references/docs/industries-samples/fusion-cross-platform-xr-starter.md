---
title: Cross-platform XR Starter
url: https://doc.photonengine.com/fusion/v2/industries-samples/fusion-cross-platform-xr-starter
product: fusion
version: v2
language: en-us
description: "Cross-platform XR starter built with OpenXR and Fusion XR addons for Meta Quest and Samsung Android XR: synced avatars, hand tracking, grabbing and drawing."
timestamp: 2026-11-16
---

# Cross-platform XR Starter

## Overview

The **Cross-platform XR Starter** sample demonstrates how to build a cross-platform XR project on top of **OpenXR**, leveraging the **Fusion XR addons**.
No specific code was required to build this project : it is composed entirely from prefabs and components shipped with the XR addons.
It is intended as a quick-start reference for developers who want to bootstrap a networked, multi-device XR experience.

![](https://doc.photonengine.com/docs/img/fusion/v2/samples/industries/crossplatform-xr-starter/crossplatform-xr-starter.png)

The scene illustrates a few XR features:

* avatar synchronization, including hand tracking
* teleportation
* grabbing and touching objects
* 2D and 3D drawing synchronization
* haptic and audio feedback
* watch menu, used to change network parameters and to toggle between VR (fully immersive) and MR (passthrough) view
* world-grab locomotion

For a detailed understanding of how each feature works, please refer to the documentation of the addon responsible for it (see the [Used XR Addons](#used-xr-addons) section below).

### Technical Info

* This sample uses the Shared Mode topology,
* The project has been developed with Unity 6.3, Fusion 2.1.1 and Photon Voice 2.63,
* Headset firmware version:
  * Meta Quest v2.1 & v2.3
  * Samsung Android v14

> **Info**
> 
> The same APK can be installed on a Meta Quest headset or on a Samsung Android XR device.

### Before you start

To run the sample:

- Create a Fusion AppId in the [PhotonEngine Dashboard](https://dashboard.photonengine.com/en-us) and paste it into the `App Id Fusion` field in Real Time Settings (reachable from the Fusion menu).

- Create a Voice AppId in the [PhotonEngine Dashboard](https://dashboard.photonengine.com/en-us) and paste it into the `App Id Voice` field in Real Time Settings.

- Then load the main sample scene and press `Play`.

### Download

<table><thead><th>Version</th><th>Release Date</th><th>Download</th></thead><tbody><tr><td>2.1.1</td><td>Jul 09, 2026</td><td><a href="https://downloads.photonengine.com/download/fusion/fusion-cross-platform-xr-starter-2.1.1.zip?pre=sp">Fusion Cross-platform XR Starter 2.1.1</a></td></tr></tbody></table>


### Handling Input

#### Meta Quest / Samsung Android XR

* Teleport: press a stick or the dedicated teleport button to display a pointer. You will teleport on any accepted target on release.
* Touch: simply put your hand over a button to toggle it.
* Grab: put your hand over the object and grab it using the controller grab button, or pinch index and thumb when using hand tracking.
* Draw: grab a pen and press the trigger (or pinch while hand tracking) to draw on a whiteboard (2D) or in the air (3D). Change the selected color by pushing the controller stick up or down.
* Watch menu: look at your wrist to open the watch menu.
  * Wrist button: open the network parameters panel.
  * Watch face button: toggle between VR (fully immersive) and MR (passthrough) view. When passthrough is enabled, the floor and opaque walls are swapped for semi-transparent versions so you keep spatial references on the immersive scene while seeing the real environment.
* World-grab locomotion (passthrough mode only): grab the world around you to translate yourself within the scene.

### Folder Structure

The main folder `/Cross-platform-xr-starter` contains all elements specific to this sample.

The `/Photon` folder contains the Fusion and Photon Voice SDK.

The `/Photon/FusionAddons` folder contains the XR Addons used in this sample.

The `/XR` folder contains configuration files for virtual reality.

## Architecture overview

The **Cross-platform XR Starter** sample does not contain any custom code.
The scene is entirely built by composing prefabs and components provided by the Fusion XR addons.
The addons cooperate to cover rig synchronization, interactions, voice, drawing, UI and feedback.

To understand the behavior of a specific feature in depth, refer to the documentation of the addon responsible for it, listed in the next section.

## Compilation

To build the project, make sure the following options are enabled in the OpenXR settings:

- Meta Quest Support
- Android XR Support
- Hand Tracking Subsystem

With those three options enabled, the same APK can be installed on a Meta Quest headset or on a Samsung Android XR device (no additional per-platform build is required).

![](https://doc.photonengine.com/docs/img/fusion/v2/samples/industries/crossplatform-xr-starter/crossplatform-xr-starter-openxr-features.png)

## Used XR Addons

To make it easy for everyone to get started with their XR project prototyping, we provide a comprehensive list of reusable addons.
See [XR Addons](https://doc.photonengine.com/arvr/current/xr-addons/fusion-industries-addons-overview.md) for more details.

Here are the addons used in this sample.

### XRShared

The `XRShared` addon provides the shared foundation used by every other XR addon. It handles rig synchronization, basic interactions, auto-configuration scripts, and is required for the other addons to work.

It also provides the helpers used by this sample for VR/MR toggling and passthrough locomotion:

* `TogglePassthrough` (on the `HardwareRig`) reconfigures the scene when switching between VR and MR modes (swapping opaque floor/walls with their semi-transparent counterparts).
* `NamedActionManager` (and its GameObject in the scene) centralizes the actions bound to the watch buttons. To wire a button, fill the *Named Action Button Descriptors* of the `RadialMenu` on the rigs (`HardwareRig` when offline, `CrossPlatformXRStarterNetworkRig` when online).
* `InstantWorldLocomotion` enables the world-grab translation used in passthrough mode.

See [XRShared](https://doc.photonengine.com/arvr/current/xr-addons/xr-shared/fusion-industries-addons-xrshared.md) for more details.

### Blocking Contact

Used to block 2D pens on the whiteboard surface.
See [Blocking Contact](https://doc.photonengine.com/arvr/current/xr-addons/ux/fusion-industries-addons-blocking-contact.md) for more details.

### Connection Manager

Used to manage the Fusion connection (game mode, room name, user prefab, etc.).
See [Connection Manager](https://doc.photonengine.com/arvr/current/xr-addons/connection-logic/fusion-industries-addons-connectionmanager.md) for more details.

### Data Sync Helpers

Provides helper classes that simplify data synchronization for 2D and 3D drawings.
See [Data Sync Helpers](https://doc.photonengine.com/arvr/current/xr-addons/content-sync/fusion-industries-addons-datasynchelpers.md) for more details.

### Dynamic Audio Group

Adapts voice transmission to the distance between players, to optimize comfort and bandwidth.
See [Dynamic Audio Group](https://doc.photonengine.com/arvr/current/xr-addons/voice/fusion-industries-addons-dynamic-audio-group.md) for more details.

### Feedback

Centralizes sounds and manages haptic & audio feedback.
See [Feedback](https://doc.photonengine.com/arvr/current/xr-addons/ux/fusion-industries-addons-feedback.md) for more details.

### Line Drawing

Handles 3D drawing synchronization between users.
See [Line Drawing](https://doc.photonengine.com/arvr/current/xr-addons/content-sync/fusion-industries-addons-linedrawing.md) for more details.

### Magnets

Used to snap sticky notes on the whiteboard.
See [Magnets](https://doc.photonengine.com/arvr/current/xr-addons/tools/fusion-industries-addons-magnets.md) for more details.

### MetaCoreIntegration

Synchronizes the hand state of Meta's OVR hands, including finger tracking.
See [Meta Core integration](https://doc.photonengine.com/arvr/current/xr-addons/platform-specific/fusion-industries-addons-metacoreintegration.md) for more details.

### StickyNotes

Provides a ready-to-use sticky notes dispenser.
See [StickyNotes](https://doc.photonengine.com/arvr/current/xr-addons/content-sync/fusion-industries-addons-stickynotes.md) for more details.

### TextureDrawing

Provides the drawers and boards core prefabs and handles 2D drawing synchronization.
See [TextureDrawing](https://doc.photonengine.com/arvr/current/xr-addons/content-sync/fusion-industries-addons-texturedrawing.md) for more details.

### VoiceHelpers

Provides helper classes that simplify voice setup for a Fusion-based project.
See [VoiceHelpers](https://doc.photonengine.com/arvr/current/xr-addons/voice/fusion-industries-addons-voicehelpers.md) for more details.

### WatchMenu

Provides classes to create a simple interactable watch menu. In this sample, it exposes two buttons:

* a button on the wrist (bracelet) to open the network parameters panel,
* a button on the watch face to toggle between VR (fully immersive) and MR (passthrough) view.

The actions bound to these buttons are centralized through `NamedActionManager` (see [XRShared](#xrshared) above) and assigned per rig via the *Named Action Button Descriptors* of the `RadialMenu`.

See [WatchMenu](https://doc.photonengine.com/arvr/current/xr-addons/ux/fusion-industries-addons-watchmenu.md) for more details.

## 3rd Party Assets and Attributions

The sample is built around several awesome third party assets:

- [Meta Lipsync](https://developers.meta.com/horizon/licenses/oculussdk/)
- Meta Sample Framework hands
- Sounds
  - [obsydianx-interface-sfx-pack-1](https://obsydianx.itch.io/interface-sfx-pack-1)
