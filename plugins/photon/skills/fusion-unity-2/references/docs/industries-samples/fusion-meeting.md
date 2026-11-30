---
title: Meeting
url: https://doc.photonengine.com/fusion/v2/industries-samples/fusion-meeting
product: fusion
version: v2
language: en-us
description: "Multiplayer meeting sample built with Fusion: avatars, private rooms, screen sharing, whiteboards, 3D pens and voice chat on desktop, Meta Quest VR and WebGL."
timestamp: 2026-11-16
---

# Meeting

## Overview

This sample demonstrates an approach on how to develop a simple meeting application with Fusion 2.

[Watch video](https://www.youtube.com/embed/JNebZo8l7BQ)

First, the player customizes its avatar on the selection avatar screen. They can then move on to the meeting room, where a number of tools and features have been set up.

Here are some of the most notable features:

- public/private groups to separate users in different rooms
- room sound insulation when a door is closed
- 3D pens with various colors
- 2D pens with moveable drawing on a vertical or horizontal whiteboard
- screen sharing
- sticky notes
- camera
- social distancing
- interactive menu to provide tips to users

If the player launches the sample on a PC or MAC, it can choose between the Desktop mode (using keyboard & mouse) or VR mode (Meta Quest headset).

![Fusion Meeting Overview](https://doc.photonengine.com/docs/img/fusion/samples/industries/meeting/overview.jpg)

*Fusion Meeting Overview*

### Technical Info

* This sample uses the Shared Mode topology,
* Builds are available for PC, Mac, Meta Quest & WebGL,
* The project has been developed with Unity 2021.3, Fusion 2, Photon Voice 2.53,
* 2 avatars solutions are supported (home made simple avatars & Ready Player Me avatars),

### Before you start

To run the sample :

- Create a Fusion AppId in the [PhotonEngine Dashboard](https://dashboard.photonengine.com/en-us) and paste it into the `App Id Fusion` field in Real Time Settings (reachable from the Fusion menu).

- Create a Voice AppId in the [PhotonEngine Dashboard](https://dashboard.photonengine.com/en-us) and paste it into the `App Id Voice` field in Real Time Settings

- Then load the `AvatarSelection` scene and press `Play`

### Download

<table><thead><th>Version</th><th>Release Date</th><th>Download</th></thead><tbody><tr><td>2.0.5</td><td>Oct 07, 2025</td><td><a href="https://downloads.photonengine.com/download/fusion/fusion-meeting-2.0.5.zip?pre=sp">Fusion meeting 2.0.5</a></td></tr></tbody></table>


### WebGL

The Meeting sample can be build for a WebGL target.

You can test Meeting WebGL build [here](https://sample-meeting.photonengine.com/).

Due to some Unity limitations regarding WebGL builds though, a few point need specific care to work properly and are detailed [here](https://doc.photonengine.com/arvr/current/use-case-samples/metaverse/fusion-metaverse-webgl.md).

Note that this WebGL build does not support WebXR (virtual reality in the browser): while it is achievable with some open source libraries, like unity-webxr-export, it is not yet supported by default in Unity, and thus not demonstrated here.

Please, test with Google Chrome (you may encounter VP8 codec issue with Firefox).

### Handling Input

#### Desktop

##### Keyboard

* Move : WASD or ZQSD to walk
* Rotate : QE or AE to rotate
* Pen color : C to change the pen Color
* Menu : Esc to open or close the application menu

##### Mouse

* Move : left click with your mouse to display a pointer. You will teleport on any accepted target on release
* Rotate : keep the right mouse button pressed and move the mouse to rotate the point of view
* Move & rotate : keep both the left and right button pressed to move forward. You can still move the mouse to rotate
* Grab : put the mouse over the object and grab it using the left mouse button.

#### Meta Quest

* Teleport : press A, B, X,  Y, or any stick to display a pointer. You will teleport on any accepted target on release
* Touch (ie for chat bubbles lock buttons) : simply put your hand over a button to toggle it
* Grab : first put your hand over the object and grab it using controller grab button
* Pen color : move the joystick up or down to change the pen color

### Folder Structure

The main folder `/MeetingRoom` contains all elements specific to this sample.

The folder `/IndustriesComponents` contains components shared with others industries samples like [Fusion Metaverse sample](https://doc.photonengine.com/arvr/current/use-case-samples/metaverse/fusion-metaverse-overview.md).

The `/Photon` folder contains the Fusion and Photon Voice SDK.

The `/Photon/FusionXRShared` folder contains the rig and grabbing logic coming from the VR shared sample, creating a FusionXRShared light SDK that can be shared with other projects.

The `/Photon/FusionAddons` folder contains the XR Addons used in this sample.

The `/XR` folder contains configuration files for virtual reality.

## Architecture overview

The **Meeting** sample rely on the same code base than the one described in the [VR Shared page](https://doc.photonengine.com/arvr/current/technical-samples/fusion-vr-shared.md#rigs), notably for the rig synchronization.

The grabbing system used here is the alternative "local rig grabbing" implementation described in the [VR Shared - Local rig grabbing](https://doc.photonengine.com/arvr/current/technical-samples/fusion-vr-shared-hardwaregrabbing.md) page.

Aside from this base, the sample, like the other Industries samples, contains some extensions to the FusionXRShared or XR Addons, to handle some reusable features like synchronized rays, locomotion validation, touching, teleportation smoothing or a gazing system.

## Used XR Addons

To make it easy for everyone to get started with their 3D/XR project prototyping, we provide a comprehensive list of reusable addons.
See [XR Addons](https://doc.photonengine.com/arvr/current/xr-addons/fusion-industries-addons-overview.md) for more details.

Here are the addons we've used in this sample.

### XRShared

XRShared addon provides the base components to create a XR experience compatible with Fusion.
It is in charge of the players' rig parts synchronization, and provides simple features such as grabbing and teleport.

See [XRShared](https://doc.photonengine.com/arvr/current/xr-addons/xr-shared/fusion-industries-addons-xrshared.md)  for more details.

### Spaces

We reused the same approach than the one used in the Metaverse samples to allow several instances of the same room. So, users have the possibility to join the public room or a private meeting room by specyfing a room number. This choice can be made in the avatar selection screen or later with the application menu.

See [Space XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/connection-logic/fusion-industries-addons-spaces.md) for more details.

### ConnectionManager

We use the `ConnectionManager` addon to manage the connection launch and spawn the user representation.

See [ConnectionManager Addons](https://doc.photonengine.com/arvr/current/xr-addons/connection-logic/fusion-industries-addons-connectionmanager.md) for more details.

### Extended Rig Selection

We use this addon to switch between the various rigs required in this sample. Indeed, we need three configurations in this sample :

- VR rig for Meta build,
- Desktop rig for Windows and Mac client,
- no rig to build the Windows recorder application in charge to stream desktop on the screen (indeed, we do not need to spawn a network rig in this mode).

So, the Extended Rig Selection setup is the following :

![Fusion Meeting Extended Rig Selection](https://doc.photonengine.com/docs/img/fusion/samples/industries/meeting/meeting_extendedrigselection.jpg)

*Fusion Meeting Extended Rig Selection*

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

We use the locomotion validation addon to limit the player's movements (stay in the room, avoid furniture, etc.).

See [Locomotion Validation XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/tools/fusion-industries-addons-locomotionvalidation.md) for more details.

### Dynamic Audio group

We use the dynamic audio group addon to enable users to chat together, while taking into account the distance between users to optimize comfort and bandwidth consumption.

See [Dynamic Audio Group XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/voice/fusion-industries-addons-dynamic-audio-group.md) for more details.

### Audio Room

In addition, we wanted to illustrate how to soundproof people who are not in the same room.
So, we have created two rooms in the scene seperated by a sliding door.

![Fusion Meeting Sliding Door Audio Room](https://doc.photonengine.com/docs/img/fusion/samples/industries/meeting/audioroom.jpg)

*Fusion Meeting Sliding Door Audio Room*

We use the `AudioRoom` addon to manage the dynamic audio group update according to the door status. The door opening and closing are triggered by buttons which call the `AudioDoor.ToogleDoor()` method.
To door animation is managed by the `TriggerDoorAnimation` class which listen to the `OnStatusChange()` event received from the `AudioDoor` class.

See [Audio Room XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/voice/fusion-industries-addons-audio-room.md) for more details.

### Screen Sharing

Users can share their computer screen and broadcast it on the meeting room's large screen.
Unlike the "Stage ScreenSharing" sample, here there is no authorization management: the last user to start a broadcast takes control of the screen. This is managed by the `EmissionOrchestrator` which implements the `IEmitterListener` interface.
So when a client starts a screen share, the `PlayerId` is saved :

- either directly by the client itself if it has the State Authority over the screen,
- or using a RPC if the client doesn't have the State Authority.

```csharp
public void SetEmitter(PlayerRef emitter, string name)
{
    if (Object.HasStateAuthority)
    {
        EmittingPlayer = emitter;
        EmittingPlayerName = name;
    }
    else
    {
        RPC_SetEmitter(emitter, name);
    }
}
    
[Rpc(sources: RpcSources.All, targets: RpcTargets.StateAuthority)]
public void RPC_SetEmitter(PlayerRef emitter, string name)
{
    EmittingPlayer = emitter;
    EmittingPlayerName = name;
}
```

As soon as a screen share is started by another player, the screen share is stopped with `StopEmitting()` to save resources and bandwidth.

See [Screen Sharing XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/content-sync/fusion-industries-addons-screensharing.md) for more details.

![Fusion Meeting ScreenSharing Screen](https://doc.photonengine.com/docs/img/fusion/samples/industries/meeting/screensharing-2.jpg)

*Fusion Meeting ScreenSharing Screen*

![Fusion Meeting ScreenSharing Screen](https://doc.photonengine.com/docs/img/fusion/samples/industries/meeting/screensharing-3.jpg)

*Fusion Meeting ScreenSharing Screen*

![Fusion Meeting ScreenSharing Screen](https://doc.photonengine.com/docs/img/fusion/samples/industries/meeting/screensharing-1.jpg)

*Fusion Meeting ScreenSharing Screen*

Please note :

- screensharing in FullHD resolution (1920x1080) works correctly on Quest2 and Quest3 devices.
- some higher resolutions (3440x1440 for example) work well on Quest2 but are no longer supported on Quest3 due to an operating system update.

### Drawing

The room contains whiteboards with 2D pens and several 3D pens. When the drawing is complete (i.e. when the user releases the "trigger" button), a handle is displayed. This allows the user to move 2D or 3D drawings.

See [3D & 2D Drawing XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/content-sync/fusion-industries-addons-3d-2d-drawing.md) for more details.

![Fusion Meeting 3D Drawing](https://doc.photonengine.com/docs/img/fusion/samples/industries/meeting/3D-drawing-1.jpg)

*Fusion Meeting 3D Drawing*

![Fusion Meeting 2D Drawing](https://doc.photonengine.com/docs/img/fusion/samples/industries/meeting/whiteboard-2.jpg)

*Fusion Meeting 2D Drawing*

![Fusion Meeting 2D Drawing](https://doc.photonengine.com/docs/img/fusion/samples/industries/meeting/whiteboard-3.jpg)

*Fusion Meeting 2D Drawing*

![Fusion Meeting 2D Drawing](https://doc.photonengine.com/docs/img/fusion/samples/industries/meeting/whiteboard-4.jpg)

*Fusion Meeting 2D Drawing*

### Data Sync Helpers

This addon is used here to synchronize the 3D/2D drawing points, camera picture & sticky note drawing points.

See [Data Sync Helpers XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/content-sync/fusion-industries-addons-datasynchelpers.md) for more details.

### Blocking contact

We use this addon to block 2D pens and drawing' pin on whiteboard surfaces.

See [Blocking Contact XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/ux/fusion-industries-addons-blocking-contact.md) for more details.

### Interactive Menu

This addon is used to display tips on how to use pens or a delete button on drawings.

See [Interactive Menu XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/ux/fusion-industries-addons-interactive-menu.md) for more details.

![Fusion Meeting Interactive Menu for meeting sample](https://doc.photonengine.com/docs/img/fusion/samples/industries/meeting/meeting_interactivemenu-tips.jpg)

*Fusion Meeting Interactive Menu for meeting sample*

![Fusion Meeting Interactive Menu for meeting sample](https://doc.photonengine.com/docs/img/fusion/samples/industries/meeting/meeting_interactivemenu-action.jpg)

*Fusion Meeting Interactive Menu for meeting sample*

### Sticky notes

This addon allows users to spawn sticky notes in the scene.
Compare to the addon prefab, a text layer has been added to the notes (see `StickyNoteText` class). The note gets the keyboard focus when the user touch the note.
The color of the note can be changed using the C key on the keyboard (deskop mode) or moving the joystick up and down (VR mode)

See [Sticky Notes Addons](https://doc.photonengine.com/arvr/current/xr-addons/content-sync/fusion-industries-addons-stickynotes.md) for more details.

![Fusion Meeting Sticky Notes for meeting sample](https://doc.photonengine.com/docs/img/fusion/samples/industries/meeting/stickynotes.jpg)

*Fusion Meeting Sticky Notes for meeting sample*

### Texture Drawing

This addon is used to synchronized the texture edition on sticky notes.

See [Texture Drawings](https://doc.photonengine.com/arvr/current/xr-addons/content-sync/fusion-industries-addons-texturedrawing.md) for more details.

### Magnets

Notes can be snaped on the board thanks to the Magnet addon.

See [Magnet Addons](https://doc.photonengine.com/arvr/current/xr-addons/tools/fusion-industries-addons-magnets.md) for more details.

### Desktop Focus Mode

As it is difficult to use a 2D pen to draw on a whiteboard while being in 3D, the `ScreenDrawing` class relies on the "Desktop Focus Mode" addon to activate the focus mode and display a specific user interface.

![Fusion Meeting Desktop Focus Mode](https://doc.photonengine.com/docs/img/fusion/samples/industries/meeting/desktop-focus-mode.jpg)

*Fusion Meeting Desktop Focus Mode*

See [Desktop Focus XR Addon](https://doc.photonengine.com/arvr/current/xr-addons/ux/fusion-industries-addons-desktop-focus-mode.md) for more details.

### Feedback

We use the `Feedback` addon to centralize sounds used in the application and to manage haptic & audio feedbacks.

See [Feedback Addons](https://doc.photonengine.com/arvr/current/xr-addons/ux/fusion-industries-addons-feedback.md) for more details.

## Compilation

We use the same Unity scenes for the normal client and for the recorder client (to stream a desktop on the screen).
So, we have to make some manual modifications depending on the client we want to compile.

### Recorder Client Compilation

So, to compile the recorder application, you have to follow 2 steps :

1/ Open the `AvatarSelection` scene : on the `LoadMainSceneInRecorderMode` game object, check the box `Is Recorder Compilation Mode` to load the main scene directly without loading the avatar selection scene.
This tips is required because the scene list must be identical for the normal client and for the recorder.

2/ Open the `MeetingRoom` scene : on the `ExtendedRigSelection` game object, `ExtendedRigSelection` class, set the `Selection Mode` parameter to `Selected by User Pref`.

3/ Change some Unity parameters :

![Fusion Meeting Room Screen Sharing Recorder Unity Parameters](https://doc.photonengine.com/docs/img/fusion/samples/industries/meeting/meeting_recorder_unity_settings.jpg)

*Fusion Meeting Room Screen Sharing Recorder Unity Parameters*

- `Project Settings` / `Player` :
  
  - Change `Product name` : add 'Recorder' for example

- `Project Settings` / `Player` / `Resolution and Presentation` / `Resolution`
  
  - Fullscreen Mode : Windowed
  - Default Screen Width : 640
  - Default Screen Height : 380
  - Resizable : No
  - Allow Fullscreen : No

### Normal Client Compilation

So, to compile the normal client application, you have to follow 3 steps :

1/ Open the `AvatarSelection` scene : on the `LoadMainSceneInRecorderMode` game object, uncheck the box `Is Recorder Compilation Mode`.

2/ Open the `MeetingRoom` scene : on the `ExtendedRigSelection` game object, `ExtendedRigSelection` class, set the `Selection Mode` parameter to `Selected by User Pref`.

3/ Change some Unity parameters :

![Fusion Meeting Room Screen Sharing Normal Unity Parameters](https://doc.photonengine.com/docs/img/fusion/samples/industries/meeting/meeting_normal_unity_settings.jpg)

*Fusion Meeting Room Screen Sharing Normal Unity Parameters*

- `Project Settings` / `Player` :
  
  - Change `Product name` : add 'Client' for example

- `Project Settings` / `Player` / `Resolution and Presentation` / `Resolution`
  
  - Fullscreen Mode : Fullscreen Windows
  - Resizable : Yes
  - Allow Fullscreen : Yes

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
  - [Pixabay](https://pixabay.com/)
- Video
  - [Videvo Walking On The Moon](https://www.videvo.net/video/walking-on-the-moon/7/)
