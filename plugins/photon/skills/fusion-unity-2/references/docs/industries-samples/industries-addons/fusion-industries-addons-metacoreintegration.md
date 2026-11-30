---
title: Meta Core integration
url: https://doc.photonengine.com/fusion/v2/industries-samples/industries-addons/fusion-industries-addons-metacoreintegration
product: fusion
version: v2
language: en-us
description: Fusion addon syncing Meta OVR hand states and finger tracking on Quest, enabling cross-platform networked hands with visionOS OpenXR rigs in Unity.
timestamp: 2026-11-16
---

# Meta Core integration

This addon shows how to synchronize the hand state of Meta's OVR hands (including finger tracking).

It can display hands either:

- from the data received from grabbed controllers
- from finger tracking data.

It relies on the [XRHands synchronization addon](https://doc.photonengine.com/arvr/current/xr-addons/xr-shared/fusion-industries-addons-xrhandssynchronization.md) for finger tracking.

Due to that, the same network representation can be used in cross-platform applications, for instance with a visionOS rig using OpenXR and a Meta Quest rig based on OVR.

## Demo

A demo scene can be found in the `Assets\Photon\FusionAddons\MetaCoreIntegration\Demo\` folder.

Please note that to test this demo scene, the Meta packages must be installed in the project.
Alternatively, you can use the [Meta XR integration](https://doc.photonengine.com/arvr/current/technical-samples/fusion-meta-xr-integration.md) project (which includes the Meta packages) to test it directly.

## Dependencies

- XR Shared addon
- XRHands synchronization addon
- Meta XR Core SDK
- VoiceHelpers (in the demo scene, for a prefab coming from the addon used in it)

## Download

This addon latest version is included into the [XR Addons project](https://doc.photonengine.com/arvr/current/xr-addons/fusion-industries-addons-overview.md)

## Supported topologies

- shared mode

## Changelog

- Version 2.3.5: Add callback to track permission handling progress and room analysis progress in MRUKPermissionWaiter
- Version 2.3.4: Add MRUKPermissionWaiter and PassthroughCameraAccessPermissionWaiter to support PermissionsRequester system (useful when several components try to access Android permission request system)
- Version 2.3.3: Add workaround for hand tracking jumps in MetaBridgeHardwareHand
- Version 2.3.2: Remove Meta Camera sample assets (not relevant with Meta SDK v81 and further)
- Version 2.3.1: Make some internal properties/methods public, to fix a build issue for Android
- Version 2.3.0: Change WebCamTextureManager meta file & prefab to avoid GUID collision with MetaSDK v81 (PassthroughCameraAccess class)
- Version 2.2.0: MetaHardware<...> classes renaming MetaBridgeHardware<...>
- Version 2.1.2:
  - Add Meta Camera sample assets
  - Add support for OpenXR hand in meta configurations
- Version 2.1.1: Add way to position automatically transforms to match wrist and index positions
- Version 2.1.0: Update to support new XRShared architecture
- Version 2.0.3: Remove VisionOSHelpers dependency
- Version 2.0.2: Add verification for WebGL build
- Version 2.0.1:
  - Add Meta interaction SDK check and define addition
  - Enhance hand prefab's index position
- Version 2.0.0: First Version
