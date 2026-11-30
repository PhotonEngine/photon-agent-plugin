---
title: Metaverse Overview
url: https://doc.photonengine.com/fusion/v2/industries-samples/metaverse/fusion-metaverse-overview
product: fusion
version: v2
language: en-us
description: "Metaverse sample built with Fusion: music, art and game spaces linked by portals, with avatars, voice chat and friend groups on desktop and Meta Quest VR."
timestamp: 2026-11-16
---

# Metaverse Overview

## Overview

This sample demonstrates an approach on how to develop a simple Metaverse.

To do so, the application illustrates several use cases around music, art and games.
The player can move from one scene to another at will by using portals.
The player has the possibility to enjoy these different spaces with his friends only by setting up a personal group.

[Watch video](https://www.youtube.com/embed/pEib30ic_Ps)

Here are the different scenes integrated to this sample:

- Avatar selection : the first step is to select an avatar and a nickname.
- Hub : this is the player's starting point. This scene is mainly used to navigate to the other spaces.
- Picazoo : this scene is a little game consisting in finding and identifying the animals hidden in a park using paint guns.
- Music : if you feel like a DJ, this scene is for you !
- Art gallery : we illustrate here how to use an API to display artworks dynamically.

![Fusion Metaverse Overview](https://doc.photonengine.com/docs/img/fusion/samples/industries/metaverse/overview.jpg)

*Fusion Metaverse Overview*

### Technical Info

* This sample uses the Shared Mode topology,
* Builds are available for PC, Mac & Meta Quest,
* The project has been developed with Unity 2021.3, Fusion 2, Photon Voice 2.53,
* 2 avatars solutions are supported (home made simple avatars & Ready Player Me avatars),

### Before you start

To run the sample :

- Create a Fusion AppId in the [PhotonEngine Dashboard](https://dashboard.photonengine.com/en-us) and paste it into the `App Id Fusion` field in Real Time Settings (reachable from the Fusion menu).

- Create a Voice AppId in the [PhotonEngine Dashboard](https://dashboard.photonengine.com/en-us) and paste it into the `App Id Voice` field in Real Time Settings

- Then load the `AvatarSelection` scene and press `Play`

### Download

<table><thead><th>Version</th><th>Release Date</th><th>Download</th></thead><tbody><tr><td>2.0.5</td><td>Oct 07, 2025</td><td><a href="https://downloads.photonengine.com/download/fusion/fusion-metaverse-2.0.5.zip?pre=sp">Fusion Metaverse 2.0.5</a></td></tr></tbody></table>


### Handling Input

#### Desktop

##### Keyboard

* Move : WASD or ZQSD to walk
* Rotate : QE or AE to rotate

##### Mouse

* Move : left click with your mouse to display a pointer. You will teleport on any accepted target on release
* Rotate : keep the right mouse button pressed and move the mouse to rotate the point of view
* Move & rotate : keep both the left and right button pressed to move forward. You can still move the mouse to rotate
* Grab : put the mouse over the object and grab it using the left mouse button.

#### Meta Quest

* Teleport : press A, B, X,  Y, or any stick to display a pointer. You will teleport on any accepted target on release
* Touch (ie for chat bubbles lock buttons) : simply put your hand over a button to toggle it
* Grab : first put your hand over the object and grab it using controller grab button

### Folder Structure

The main folder `/Metaverse` contains all elements specific to this sample. There is a sub-folder dedicated to each use case.

The folder `/IndustriesComponents` contains components shared with others industries samples like [Fusion Meeting sample](https://doc.photonengine.com/arvr/current/use-case-samples/fusion-meeting.md).

The `/Photon` folder contains the Fusion and Photon Voice SDK.

The `/Photon/FusionXRShared` folder contains the rig and grabbing logic coming from the VR shared sample, creating a FusionXRShared light SDK that can be shared with other projects.

The `/Photon/FusionAddons` folder contains the XR Addons used in this sample.

The `/XR` folder contain configuration files for virtual reality.

## Architecture overview

The **Metaverse** sample rely on the same code base than the one described in the [VR Shared page](https://doc.photonengine.com/arvr/current/technical-samples/fusion-vr-shared.md#rigs), notably for the rig synchronization.

The grabbing system used here is the alternative "local rig grabbing" implementation described in the [VR Shared - Local rig grabbing](https://doc.photonengine.com/arvr/current/technical-samples/fusion-vr-shared-hardwaregrabbing.md) page.

Aside from this base, the sample uses some XR Addons.

## Used XR Addons

To make it easy for everyone to get started with their 3D/XR project prototyping, we provide a comprehensive list of reusable addons.
See [XR Addons](https://doc.photonengine.com/arvr/current/xr-addons/fusion-industries-addons-overview.md) for more details.

Here are the addons we've used in this sample.

### XRShared

XRShared addon provides the base components to create a XR experience compatible with Fusion.
It is in charge of the players' rig parts synchronization, and provides simple features such as grabbing and teleport.

See [XRShared](https://doc.photonengine.com/arvr/current/xr-addons/xr-shared/fusion-industries-addons-xrshared.md)  for more details.

### Spaces

Spaces addon is used to allow users to switch from a scene to another.

Also, users have the possibility to join the public group or a private group by specyfing a group number.
This choice can be made in the avatar selection screen or later with the application menu.

See [Space XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/connection-logic/fusion-industries-addons-spaces.md) for more details.

### ConnectionManager

We use the `ConnectionManager` addon to manage the connection launch and spawn the user representation.

See [ConnectionManager Addons](https://doc.photonengine.com/arvr/current/xr-addons/connection-logic/fusion-industries-addons-connectionmanager.md) for more details.

### Extended Rig Selection

We use this addon to switch between the two rigs required in this sample :

- VR rig for Meta build,
- Desktop rig for Windows and Mac client,

See [Extended Rig Selection XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/connection-logic/fusion-industries-addons-extended-rig-selection.md) for more details.

### Avatar

This addon supports avatar functionality, including a set of simple avatars.

See [Avatar XR Addon](https://doc.photonengine.com/fusion/v2/industries-samples/industries-addons/fusion-industries-addons-avatar.md) for more details.

### Ready Player Me Avatar

This addon handles the Ready Player Me avatars integration.

See [Ready Player Me Avatar XR Addon](https://doc.photonengine.com/fusion/v2/industries-samples/industries-addons/fusion-industries-addons-readyplayerme-avatar.md) for more details.

### Social distancing

To ensure comfort and proxemic distance, we use the social distancing addon.

See [Social Distancing XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/ux/fusion-industries-addons-social-distancing.md) for more details.

### Locomotion validation

We use the locomotion validation addon to limit the player's movements (stay in defined scenes limits).

See [Locomotion Validation XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/tools/fusion-industries-addons-locomotionvalidation.md) for more details.

### Dynamic Audio group

We use the dynamic audio group addon to enable users to chat together, while taking into account the distance between users to optimize comfort and bandwidth consumption.
So, the networked user prefab (`MetaverseNetworkRig`) has the `DynamicAudioGroupMember` class.

See [Dynamic Audio Group XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/voice/fusion-industries-addons-dynamic-audio-group.md) for more details.

Note: if a lot of people gather to a single place, the traffic might reach high numbers anyway: for such need, additional limitations (dynamic proximity distance decreasing with the density, hard limit to the number of followed users, ...) would be relevant.

### Desktop Focus Mode

This addon is used in :

- the ArtGallery scene to zoom on artworks and descriptions
- the Music scene to use the DJ's pads

See [Desktop Focus XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/ux/fusion-industries-addons-desktop-focus-mode.md) for more details.

### Feedback

We use the `Feedback` addon to centralize sounds used in the application and to manage haptic & audio feedbacks.

See [Feedback Addons](https://doc.photonengine.com/arvr/current/xr-addons/ux/fusion-industries-addons-feedback.md) for more details.

### Third party components

- [Oculus Integration](https://assetstore.unity.com/packages/tools/integration/oculus-integration-82022)
  - [Oculus Lipsync](https://developer.oculus.com/licenses/oculussdk/)
  - Oculus Sample Framework hands
- [Ready player me](https://docs.readyplayer.me/ready-player-me/integration-guides/unity)
  - [GLTF utility](https://github.com/Siccity/GLTFUtility)
  - [NewtonSoft.Json](http://docs.unity3d.com/Packages/com.unity.nuget.newtonsoft-json@2.0/license/Third Party Notices.html)
- Sounds
  - [nathangibson-Universal UI Soundpack](https://ellr.itch.io/universal-ui-soundpack)
  - [obsydianx-interface-sfx-pack-1](https://obsydianx.itch.io/interface-sfx-pack-1)
  - [Pixabay](https://pixabay.com/)
  - [OpenGameArt](https://opengameart.org/content/8-fat-drum-beat-loops-pack-club-drums)
- 3D assets :
  - [kenney](https://www.kenney.nl/assets/category:3D)
  - [Quaternius](https://quaternius.com/)
  - [Low poly elephant](https://skfb.ly/6SntZ) by MrEliptik is licensed under Creative Commons Attribution (http://creativecommons.org/licenses/by/4.0/)
- Audio Vizualization :
  - Alexey Botkov [nomand.co](http://nomand.co) & Peter Olthof [Peer Play](http://www.peerplay.nl)
