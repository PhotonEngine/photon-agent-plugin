---
title: Expo
url: https://doc.photonengine.com/fusion/v2/industries-samples/fusion-expo
product: fusion
version: v2
language: en-us
description: "Social multiplayer sample for up to 100 players with Fusion and Photon Voice: avatars, chat bubbles, 3D drawing and whiteboards on desktop and Meta Quest VR."
timestamp: 2026-11-16
---

# Expo

## Overview

The **Fusion Expo** sample demonstrates an approach on how to develop a social application for up to 100 players with Fusion.

Each player is represented by an avatar and can talk to other players if they are located in the same chat buble thanks to Photon Voice SDK.

[Watch video](https://www.youtube.com/embed/aurl48QguWw)

Some of the highlights of this sample are :

* First, the player customizes its avatar on the selection avatar screen,
* Then, they can join the Expo scene. If the player launches the sample on a PC or MAC, it can choose between the Desktop mode (using keyboard & mouse) or VR mode (Meta Quest headset).
* Players can talk to each other if they are located in the same static chat bubble. In each static chat bubble, a lock button is available to prevent new players from entering.
* Also, if two players are close to each other, a dynamic chat bubble is created around the players.
* Some 3D pens are available to create 3d drawing. Each 3D drawing can be moved using the anchor.
* Also, a classic whiteboard is available. Each drawing can be moved using the anchor.
* Players can move to a new location (new scene loading).

More technical details are provided directly in the code comments.

![Fusion Expo](https://doc.photonengine.com/docs/img/fusion/samples/industries/fusion-expo/expo_overview.png)

*Fusion Expo*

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

<table><thead><th>Version</th><th>Release Date</th><th colspan="2">Download</th></thead><tbody><tr><td>2.0.5</td><td>Oct 07, 2025</td><td><a href="https://downloads.photonengine.com/download/fusion/fusion-expo-2.0.5.zip?pre=sp">Fusion Expo 2.0.5</a></td><td><a href="/fusion/v2/industries-samples/fusion-expo">Release Notes</a></td></tr></tbody></table>


### Handling Input

#### Desktop

##### Keyboard

* Move : WASD or ZQSD to walk
* Rotate : QE or AE to rotate
* Pen color : C to change the pen Color
* Menu : Esc to open or close the application menu
* Bot spawn: press “B” to spawn one bot. Stay pressed for longer than 1 second to create 50 bots on release.

##### Mouse

* Move : left click with your mouse to display a pointer. You will teleport on any accepted target on release
* Rotate : keep the right mouse button pressed and move the mouse to rotate the point of view
* Move & rotate : keep both the left and right button pressed to move forward. You can still move the mouse to rotate
* Grab & use (3D pens) : put the mouse over the object and grab it using the left mouse button. Then you can use it using the keyboard space key

#### Meta Quest

* Teleport : press A, B, X,  Y, or any stick to display a pointer. You will teleport on any accepted target on release
* Touch (ie for chat bubbles lock buttons) : simply put your hand over a button to toggle it
* Grab : first put your hand over the object and grab it using controller grab button
* Bot spawn : press the menu button on the left controller to spawn one bot. Stay pressed for longer than 1 second to create 50 bots on release
* Pen color : move the joystick up or down to change the pen color

### Folder Structure

The main folder `/Expo `contains all elements specific to this sample.

The folder `/IndustriesComponents` contains components shared with others industries samples like [Fusion Meeting sample](https://doc.photonengine.com/arvr/current/use-case-samples/fusion-meeting.md).

The `/Photon` folder contains the Fusion and Photon Voice SDK.

The `/Photon/FusionXRShared` folder contains the rig and grabbing logic coming from the VR shared sample, creating a FusionXRShared light SDK that can be shared with other projects.

The `/Photon/FusionAddons` folder contains the XR Addons used in this sample.

The `/XR` folder contains configuration files for virtual reality.

## Architecture overview

The **Expo** sample rely on the same code base than the one described in the [VR Shared page](https://doc.photonengine.com/arvr/current/technical-samples/fusion-vr-shared.md#rigs), notably for the rig synchronization.

The grabbing system used here is the alternative "local rig grabbing" implementation described in the [VR Shared - Local rig grabbing](https://doc.photonengine.com/arvr/current/technical-samples/fusion-vr-shared-hardwaregrabbing.md) page.

Aside from this base, the sample, like the other Industries samples, contains some extensions to the FusionXRShared or XR Addons, to handle some reusable features like synchronized rays, locomotion validation, touching, teleportation smoothing or a gazing system.

### Audio

`VoiceConnection` and `FusionVoiceBridge` components start the audio Photon Voice connection along the Fusion session, the `Recorder` component catching the microphone input.
For Oculus Quest builds, additional user authorisations are required, and this request is managed by the `MicrophoneAuthorization` script.
The user prefab contains a `Speaker` and `VoiceNetworkObject` placed on its head, to project spatialized sound upon receiving voice.
For more details on Photon Voice integration with Fusion, see this page: [https://doc.photonengine.com/en-us/voice/current/getting-started/voice-for-fusion](https://doc.photonengine.com/en-us/voice/current/getting-started/voice-for-fusion)

### Bots

To demonstrate how an expo full of people would be supported by the samples, it is possible to create bots, in addition to regular users.
Bots are regular networked prefabs, whose voice has been disabled, and which are driven by a navigation mesh instead of user inputs.
The `BotNetworkRig` class also uses the locomotion validation system to only move into valid positions.

## Used XR Addons

To make it easy for everyone to get started with their 3D/XR project prototyping, we provide a comprehensive list of reusable addons.
See [XR Addons](https://doc.photonengine.com/arvr/current/xr-addons/fusion-industries-addons-overview.md) for more details.

Here are the addons we've used in this sample.

### XRShared

XRShared addon provides the base components to create a XR experience compatible with Fusion.
It is in charge of the players' rig parts synchronization, and provides simple features such as grabbing and teleport.

See [XRShared](https://doc.photonengine.com/arvr/current/xr-addons/xr-shared/fusion-industries-addons-xrshared.md)  for more details.

### Spaces

The player can move to a new world by using bridges located in the scene. Each bridge triggers a specific scene loading.

![Expo Map](https://doc.photonengine.com/docs/img/fusion/samples/industries/fusion-expo/expo_map.jpg)

*Expo Map*

To do so, each bridge has a `SpaceLoader` class in charge to load a new scene when the player collides with the box collider.

For example, the main scene called `ExpoRoomMainWithBridge` has two bridges. A first bridge will load the `ExpoRoomNorth` scene while the other bridge will trigger the `ExpoRoomSecondScene` loading.
So, now, there are three posibilities regarding the player spawn position :

- a random position close to the palm trees when the player join the game at first,
- a position near the first bridge when the player come back from the `ExpoRoomNorth` scene,
- a position near the second bridge when the player come back from the `ExpoRoomSecondScene` scene.

To determine the correct spawn position, a `SpawnManager` is required in each scene.
It changes the default behavior of the `RandomizeStartPosition` component, to define where the player should appear when he comes from another scene (or in case of reconnection).

![Expo bridge](https://doc.photonengine.com/docs/img/fusion/samples/industries/fusion-expo/expomainwithbridge.jpg)

*Expo bridge*

Also, users have the possibility to join the public group or a private group by specyfing a group number.
This choice can be made in the avatar selection screen or later with the application menu.

See [Space XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/connection-logic/fusion-industries-addons-spaces.md) for more details.

### Connection Manager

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

See [Dynamic Audio Group XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/voice/fusion-industries-addons-dynamic-audio-group.md) for more details.

### Audio Room

The `AudioRoom` addon is used to soundproof chat bubbles.

See [Audio Room XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/voice/fusion-industries-addons-audio-room.md) for more details.

### Chat Bubble

This addon provides the static chat bubbles included in the Expo scenes. Additionally, it handles the dynamic chat bubble that appears when two players are close to each other.

See [Chat Bubble XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/voice/fusion-industries-addons-chatbubble.md) for more details.

### Drawing

The main Expo scenes contains whiteboards with 2D pens and several 3D pens. When the drawing is complete (i.e. when the user releases the "trigger" button), a handle is displayed. This allows the user to move 2D or 3D drawings.

See [3D & 2D Drawing XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/content-sync/fusion-industries-addons-3d-2d-drawing.md) for more details.

### Data Sync Helpers

This addon is used here to synchronize the 3D/2D drawing points.

See [Data Sync Helpers XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/content-sync/fusion-industries-addons-datasynchelpers.md) for more details.

### Blocking contact

We use this addon to block 2D pens and drawing' pin on whiteboard surfaces.

See [Blocking Contact XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/ux/fusion-industries-addons-blocking-contact.md) for more details.

### Virtual Keyboard

A virtual keyboard is required to customize the player name or room ID.

See [Virtual Keyboard XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/tools/fusion-industries-addons-virtualkeyboard.md) for more details.

### Touch Hover

This addon is used to increase player interactions with 3D objects or UI elements. Interactions can be performed with virtual hands or a ray beamer.

See [Touch Hover XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/ux/fusion-industries-addons-touch-hover.md) for more details.

### Feedback

We use the `Feedback` addon to centralize sounds used in the application and to manage haptic & audio feedbacks.

See [Feedback Addons](https://doc.photonengine.com/arvr/current/xr-addons/ux/fusion-industries-addons-feedback.md) for more details.

## Third party components

- [Oculus Integration](https://assetstore.unity.com/packages/tools/integration/oculus-integration-82022)
  - [Oculus Lipsync](https://developer.oculus.com/licenses/oculussdk/)
  - Oculus Sample Framework hands
- [Ready player me](https://docs.readyplayer.me/ready-player-me/integration-guides/unity)
  - [GLTF utility](https://github.com/Siccity/GLTFUtility)
  - [NewtonSoft.Json](http://docs.unity3d.com/Packages/com.unity.nuget.newtonsoft-json@2.0/license/Third Party Notices.html)
- Sounds
  - [nathangibson-Universal UI Soundpack](https://ellr.itch.io/universal-ui-soundpack)
  - [obsydianx-interface-sfx-pack-1](https://obsydianx.itch.io/interface-sfx-pack-1)
