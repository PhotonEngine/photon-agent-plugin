---
title: Voice Helpers
url: https://doc.photonengine.com/fusion/v2/industries-samples/industries-addons/fusion-industries-addons-voicehelpers
product: fusion
version: v2
language: en-us
description: "Components to quickly set up Photon Voice in a Fusion XR project: automatic recorder setup, microphone permissions, spatialized headset voice and lipsync demo."
timestamp: 2026-11-16
---

# Voice Helpers

This module provides some components to help set up Photon Voice for a Fusion XR project.

The detailed way to integrate Photon Voice into a Fusion project is detailed in the [Voice - Fusion Integration](https://doc.photonengine.com/voice/current/getting-started/voice-for-fusion) page, and this addon mostly streamline the process.

## Voice setup

### Runner

The `FusionVoiceSetup` component can be placed on a game object having a `NetworkRunner` component. It will automatically add a `FusionVoiceClient` component, and if no `Recorder` is provided, it will create one and configure it in the most appropriate way.

As the addon targets VR platforms, where microphone access should often be requested, the script also adds a `MicrophonePermission` component to the recorder if needed.

The addon also include a sample `Runner` prefab with everything configured.

### NetworkRig

The addon includes a `NetworkHeadsetVoice`, that can be directly added under the game object holding the `NetworkHeadset` component. In addition to handling Photon Voice connection, this game object has an `AudioSource` properly configured to make sure that the user voice will be spatialized.

A sample `NetworkRigWithVoice` prefab is a ready to use player prefab network rig with voice included on its headset.

## Demo

A demo scene can be found in `Assets\Photon\FusionAddons\VoiceHelpers\Demo\Scenes\` folder.
It includes a very simple lip synchronization script, `SimpleLipsync`, that determine the user voice level, and displays renderers accordingly (either a muted renderer, `mutedRender`, or a random renderer among the list `speakingRenderers` when the voice level is high enough).

![Lipsync demo](https://doc.photonengine.com/docs/img/fusion/v2/samples/industries/fusion-xr-addons/voicehelpers-lipsync.gif)

*Lipsync demo*

## Dependencies

- XRShared addon
- XR Core (for helper scripts)

## Download

This addon latest version is included into the [XR Addons project](https://doc.photonengine.com/arvr/current/xr-addons/fusion-industries-addons-overview.md)

## Supported topologies

- shared mode

## Changelog

- Version 2.1.2: Fix permission waiter location in automatic setup
- Version 2.1.1: Add missing mixer, used in headset prefabs
- Version 2.1.0: Add FusionVoiceClientPermissionWaiter (and FusionVoiceSetupWithPermissionsRequester) to support PermissionsRequester system (useful when several components try to access Android permission request system)
- Version 2.1.0: Update to support new XRShared architecture
- Version 2.0.5:
  - Add define check to prevent first install error (while Fusion weaver define is not already set)
- Version 2.0.4:
  - Material parameter update for Unity 6
  - Use FindAnyObjectByType & FindObjectsByType to remove warnings
- Version 2.0.3: Add VoiceFadeConnectionManager to enable the fade of the XR camera during voice connection (the Unity mic setup induce a slight unpleasant freeze)
- Version 2.0.2: Add preview of MicrophoneSelector (not yet fully functional)
- Version 2.0.1: Add define checks (to handle when Fusion not yet installed)
- Version 2.0.0: First release
