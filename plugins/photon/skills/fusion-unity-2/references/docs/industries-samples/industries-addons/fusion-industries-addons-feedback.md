---
title: Feedback
url: https://doc.photonengine.com/fusion/v2/industries-samples/industries-addons/fusion-industries-addons-feedback
product: fusion
version: v2
language: en-us
description: Fusion Feedback addon adds haptic and audio feedback to networked VR interactions in Unity, with SoundManager, UI audio feedback and grabbable object support.
timestamp: 2026-11-16
---

# Feedback

This addons provides several classes to generate haptic and audio feedbacks.

## Audio feedback

### Sound

This class defines the common parameters of the sounds played in the application :

    - name
    - audio clip 
    - volume
    - pitch
    - spatial blend
    - loop
    - audio mixer

### SoundManager

`SoundManager` can be added to a scene in order to centralize all sounds that are played in the application thanks to the public `sounds` list.
It provides several methods to play a sound selected by its name.
An `AudioSource` should be added the `SoundManager` in order to play the sounds if no audio source parameter is provided.

### Feedback

Feedback manages the audio and haptic feedbacks for `NetworkGrabbable` objects. The scene must have a `SoundManager`.
It provides methods to :

- start/pause/stop playing audio feedback,
- start playing audio and haptic feeback in the same time

If the audio source is not defined or not find on the object, `Feedback` uses the `SoundManager` audio source.

### Fade Audio Source

`FadeAudioSource` is a utility class to increase an `audiosource` volume from a starting point to a target volume within a given period of time.

### UIAudioFeedback

`UIAudioFeedback` class can be used is usefull to add audio feedback if user interacts with UI elements.
It searchs for UI component on the game object (button, slider, toggle) and add listener in order to play a sound when the user clicks on it (button) or when the value changed (slider & toggle).

## Demo

A demo scene can be found in `Assets\Photon\FusionAddons\Feedback\Demo\Scenes\` folder.

![Fusion Industries Feedback](https://doc.photonengine.com/docs/img/fusion/samples/industries/industries-addons/feedback.jpg)

*Fusion Industries Feedback*

The scene contains a very simple drum with two pads and two drumsticks. Also, a `SoundManager` is located under the `ConnectionManager` game object.
Each drum stick has the `Feedback` and `DrumStick` components.
`DrumStick` class is responsible for controlling which object has been touched with the drumstick and for playing haptic and audio feedback through the `Feedback` class.
If the object is a drum pad, then it asks the `Drum` to play the associated sound.

## Download

This addon latest version is included into the [XR Addons project](https://doc.photonengine.com/arvr/current/xr-addons/fusion-industries-addons-overview.md)

## Supported topologies

- shared mode

## Changelog

- Version 2.1.4: Fix prefab
- Version 2.1.3: Create prefabs for demo scene
- Version 2.1.2: Compatibility with Fusion 2.1
- Version 2.1.1: Improvement to find the audio source in some edge cases
- Version 2.1.0: Update to support new XRShared architecture
- Version 2.0.11: Modification for Asset Store
- Version 2.0.10: Use FindAnyObjectByType to remove warnings
- Version 2.0.9: Small change to limit unneeded warning messages
- Version 2.0.8: Add PlaySoundWithDelay method + fix missing script on prefab
- Version 2.0.7: Add AmbiantsoundManager to play ambient sounds
- Version 2.0.6: Add SessionEventManager to provide feedback on connection, using the SoundManager as sound library
- Version 2.0.5: Add the possibility to specify the audio source position before playing a sound
- Version 2.0.4: Update to match latest XRShared interfaces
- Version 2.0.3: Compatibility with IFeedbackHandler interface from XRShared
- Version 2.0.2:
  - Fix to ensure compatibility with VisionOSHelpers addon.
  - Prevent crash in case of missing sound manager.
- Version 2.0.1: Remove duplicate code + add UIAudioFeedback + fix debugLog
- Version 2.0.0: Fusion 2.0 support
- Version 1.0.2: Namespace modification
- Version 1.0.1: Add demo scene + add namespace
- Version 1.0.0: First release
