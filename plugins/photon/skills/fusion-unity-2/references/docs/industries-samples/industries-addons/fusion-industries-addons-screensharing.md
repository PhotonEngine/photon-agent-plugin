---
title: Screen sharing
url: https://doc.photonengine.com/fusion/v2/industries-samples/industries-addons/fusion-industries-addons-screensharing
product: fusion
version: v2
language: en-us
description: "Share a desktop screen in Unity XR apps with the Photon Video SDK and uWindowCapture: stream capture, remote playback, Meta Quest shader support."
timestamp: 2026-11-16
---

# Screen sharing

This module demonstrates how to use the Photon Video SDK to share the user screen, captured through the [uWindowCapture](https://github.com/hecomi/uWindowCapture) third party module.

## Concepts

### Photon VideoSDK

The Photon Video SDK is a special version of the Photon Voice SDK, including support for video streaming.

More details are available in its dedicated README, available on the SDK download page [Photon video SDK](https://www.photonengine.com/sdks#voice-sdkvoicephotonvideosdk).

The capture of video streams can be made with recorders implementing `IVideoRecorderPusher`, and the playback can be handled by players implementing `IVideoPlayer`.

### uWindowCapture

In this module, the screen content is captured by uWindowCapture.

[uWindowCapture](https://github.com/hecomi/uWindowCapture) offers specific windows capture, or full desktop capture. In this sample, for simplification, only full desktop capture is supported.

The `uWindowCaptureRecorder` class implementing the `IVideoRecorderPusher` interface allows to collect frames for the PhotonVideo SDK.

To enable it, `U_WINDOW_CAPTURE_RECORDER_ENABLE` has to be added to the define symbols.

## Module logic

![Screen sharing image transfer logic](https://doc.photonengine.com/docs/img/fusion/samples/industries/industries-addons/screensharing_logic.jpg)

*Screen sharing image transfer logic*

### Screen sharing emission

#### Setup

To be able to emit, the scene must contain:

- a `ScreenSharingEmitter` component: it starts and stops the capture and screen sharing emission.
- a `UwcManager` component: it allows the screen to be capture by uWindowCapture
- a `uWindowCaptureRecorder` component: it collects the uWindowCapture texture and pass it to the PhotonVideo SDK
- some component calling `ConnectScreenSharing()` and `DisconnectScreenSharing()` on the ScreenSharingEmitter component
- a `FusionVoiceClient` component on the `NetworkRunner` gameobject, that starts the voice session (see [Voice - Fusion Integration](https://doc.photonengine.com/voice/current/getting-started/voice-for-fusion))

Please note :

- screensharing in FullHD resolution (1920x1080) works correctly on Quest2 and Quest3 devices.
- some higher resolutions (3440x1440 for example) work well on Quest2 but are no longer supported on Quest3 due to an operating system update.

#### Start emitting

To be able to send video, a Photon Voice connection has to been initialized. The module suppose this is already being done classicaly, and looks in the `Update()` to know when the session is started.

Upon calling `ConnectScreenSharing()`, `ScreenSharingEmitter` will first wait for the voice session initialization to be finished.

Then, it will also wait for the uWindowCapture initialization to be finished. This is done through the `uWindowCaptureRecorder` `OnReady` callback.

When everything is ready, a transmission channel (a "voice") is created by calling `VoiceClient.CreateLocalVoiceVideo` on the `FusionVoiceClient`: from now on, the recorder will stream the desktop capture.

If an `IEmitterListener` is provided, it will be warn of the emission start with the `OnStartEmitting` callback.

*Note: in multiscreen situations, it is possible to chosse the desktop shared by calling `SelectDesktop` with a screen id, starting at 0.*

### Stop emitting

Calling `DisconnectScreenSharing()` disconnect the video streaming voice.

If an `IEmitterListener` is provided, it will be warn of the emission end with the `OnStopEmitting` callback.

### Screen sharing reception

#### Setup

To be able to receive screen sharing, the scene must contain:

- a `ScreenSharingReceiver` component: it detects new video connections, then creates the video player and the associated texture.
- a `ScreenSharingScreen` component: it describes the receiving renderer, and ensure to pass the proper data required by the Oculus Quest shader.

Optionally, it is possible to set up a LOD screen handler, to enable mip mapping (useful for low pixel density screens, like on VR headsets).

#### ScreensharingReceiver

The receiver watch for new voice connections, with the `VoiceClient.OnRemoteVoiceInfoAction` callback, whose code is a video codec.

Upon such a connection, it creates a video player with `Platform.CreateVideoPlayerUnityTexture`.

Then, when this video player is ready (`OnVideoPlayerReady`), it creates a material containing the video player texture, and pass it to the `ScreenSharingScreen` with `EnablePlayback`: the screen will then change its renderer material to this new one.

#### Oculus Quest shader

A specific settings requires a custom shader for the Oculus Quest:

- if the URP pipeline is used
- on Android (that is the case for the Oculus quest)
- if single-passed (or multi-view) rendering is used (which is common in VR)

For this configuration, the default Photon Video shader won't work.

This module provides a specific `QuestVideoTextureExt3D` shader to handle this, and the `ScreenReceiver` use it when needed.

To work, this shader needs to receive during each update some additional info about the renderer: it is handled in the `ScreenSharingScreen` `Update()`.

Make sure to add this shader in the `Always Included Shaders` list (Unity Project Settings/Graphics)

*Important note:*

This shader does not support that several meshes using it are visible at the same time: only one meshes would render.
If you are in a setup where several video surfaces could be displayed at the same time, with single-pass on Meta quest, on the `ScreenReceiver`, check *"Automatically add texture projection"*: this will automatically add a `ScreenSharingScreenTextureProjection` component  (see "Mip-mapping and multiple simultaneous screen handling" section below). This component converts the special Android video texture into a regular texture, which can be displayed normally as many times as needed.

### Mip-mapping and multiple simultaneous screen handling

The texture created on the fly by the video SDK cannot provide mip-mapping. On some platforms with low density of pixels, like VR headsets, it might lead to shivering effects.

To handle that, the `ScreenSharingScreenTextureProjection` drives a camera, that capture at a slow rate a picture of the video texture, to project it on another renderer, which does support mip mapping.

Note that if several meshes display a video material using the `QuestVideoTextureExt3D` shader, only one is visible. Using a `ScreenSharingScreenTextureProjection` component also solves this, by showing to the user camera a regular texture.

However, if the projection camera could "trigger" several of those meshes (if they are close to each other ...), then the `ScreenSharingScreenTextureProjection`'s texture result who also vanish (as its camera would have several `QuestVideoTextureExt3D` material active at the same time). To avoid that, this component detects when several meshes use a `ScreenSharingScreenTextureProjection` component, and makes sure that only one is rendered at the same time.

### Webcam emission

A variant of the emitter logic exists for webcam-based use cases. For these ones, the `WebcamEmitter` class should be used.

In addition to a logic similar to the `ScreensharingEmitter`, the `WebcamEmitter` supports 2 additional features:

- *emitter controllers*: a component implementing the `IEmitterController` interface can be provided, to give details about the desired webcam availability. The `MetaWebcamController` component for instance provides support for the Meta Quest headset camera.
- *user data payload*:
  - if `userDataContent` is set to `UserDataContent.PlayerDetails`, the video communication channel will include some details about the user and the camera, that can be used on the receiving side.
  - in addition to that, if a `NetworkObject` is set in `networkScreenContainer`, its network object id will be part of the payload. Upon reception of such an id, the `ScreensharingReceiver` will try to find a `ScreenSharingScreen` under this `NetworkObject`, to display the video on it.

## Install notes

When installing uWindowsCapture in a project, its asmdef has to be added to the Photon/PhotonVoice/PhotonVoiceApi/PhotonVoice.API.asmdef, so that `uWindowCaptureRecorder` manages to access it.

## Dependencies

The current version has been tested with:

- Fusion SDK 2.0.6
- Photon Video SDK 2.58
- uWindowCapture 1.1.0

## Demo

A demo scene can be found in the `Assets\Photon\FusionAddons\ScreenSharing\Demo\Scenes\` folder :

Two clients must be used to test the scene :

- first client is the screensharing emitter : the `Emitter` game object must be enabled while the `Receiver` game object must be disabled,
- second client is the screensharing receiver : the `Emitter` game object must be disabled while the `Receiver` game object must be enabled,

Because the `StartSharingOnVoiceConnectionAvailable` is set to true by default, the emitter starts to share the desktop when the scene is launched.

![Fusion XR Addon ScreenSharing](https://doc.photonengine.com/docs/img/fusion/samples/industries/industries-addons/screensharing.jpg)

*Fusion XR Addon ScreenSharing*

## Download

This addon latest version is included into the [XR Addons project](https://doc.photonengine.com/arvr/current/xr-addons/fusion-industries-addons-overview.md)

## Supported topologies

- shared mode

## Changelog

- Version 2.5.1:
  - Add support to render image in UI canvas (RawImage)
- Version 2.5.0:
  - Change Screensharing.MetaWebcam to support Meta SDK v83 and rely on MRUK for camera access
  - Add option on ScreenSharingScreen to forcing using a regular material (relevant with video preview, when preview does not use Android Video memory - here, when using a MetaWebcamVideoRecorder whose preview is a regular texture)
  - Do not add a ScreenSharingScreenTextureProjection when the ScreenSharingScreen uses a regular material
  - Add an option to skip using the ScreenSharingScreenTextureProjection projection mechanism when only on view is streaming (relevant if the screen projection is only used to deal with the video shader for Android issue when 2 video are visible at the same time)
  - Allow WebcamEmitter to use a recorder coming from a ICustomRecorderEmitterController instead of the default Video SDK one
  - Add MetaWebcamVideoRecorder to stream using Meta MRUK PassthroughCameraAccessTexture texture (when setting MetaWebcamController.streamWithPassthroughCameraAccessTexture to true)
  - Add MetaWebcamPermissionRequester to manage permissions when using low level API streaming (when setting MetaWebcamController.streamWithPassthroughCameraAccessTexture to false)
- Version 2.4.3: Move Meta Camera sample asset to MetaCoreIntegration addons
- Version 2.4.2: Change asmdef to allow usage of Screensharing.MetaWebcam when the Photon video SDK is not installed
- Version 2.4.1: Change asmdef to avoid error on prefabs when the video SDK is not present
- Version 2.4.0:
  - Update the IEmitterController interface (add OnStopEmitting() & OnStartEmitting())
  - ScreensharingReceiver : update to support the registration process on a list of voice client
  - ScreeSharingTextureProjection : update to take into account the user's scale (for giant mode) for the screenRenderTextureCamera position
- Version 2.3.0: Update to support new XRShared architecture
- Version 2.2.1:
  - Ensure compatibility with video SDK 2.59
  - Allow automatic reconnection of the screensharing emitter on desktop id change.
  - Fix screen sharing demo scene preview
  - Add the SubsampledLayoutDesactivation editor script, to automatically disable the MetaXRSubsampledLayout option, that is only compatible with Vulkan, which cannot be used with the Photon Video SDK
  - Removed sample Texture encoder (not relevant for android target, nor compatible with visio SDK 2.59)
- Version 2.2.0:
  - use Video SDK preview in WebcamEmitter (in conjonction with a target ScreenSharingScreen)
  - Rename ScreenSharingLODHandler to ScreeSharingTextureProjection
  - Add a automaticallyAddTextureProjection option on ScreenSharingScreen to automatically add a ScreeSharingTextureProjection on Android
  - Improve ScreeSharingTextureProjection automatic setup (camera, projection renderer, ...)
  - Move most of special shader handling logic to ScreenSharingScreen
- Version 2.1.0:
  - Update QuestVideoTextureExt3D shader to support scene with passthrough
  - ScreensharingReceiver refactoring
  - Update ScreenSharingScreen : add IScreenSharingScreenListener interface + change EnablePlayback signature (playerId & userData parameters added)
  - Update ScreenSharingScreenLODHandler to help scene integration
  - Support Webcam video streaming
- Version 2.0.4: Update for PhotonVoice Video SDK 2.57
- Version 2.0.3: Fix localVoiceVideo not set to null in DisconnectScreenSharing()
- Version 2.0.2: Change codec settings in the demo scene (VP8 instead of VP9)
- Version 2.0.1: Add verification before register voice client
- Version 2.0.0: Fusion 2.0 support
- Version 1.0.3: Update for PhotonVoice Video SDK 2.53
- Version 1.0.2: Move QuestVideoTextureExt3D shader in Resources directory
- Version 1.0.1: ScreenShare renamed to screensharing & cleanup + add namespace
- Version 1.0.0: First release
