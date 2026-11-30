---
title: Blocking contact
url: https://doc.photonengine.com/fusion/v2/industries-samples/industries-addons/fusion-industries-addons-blocking-contact
product: fusion
version: v2
language: en-us
description: Fusion Blocking Contact addon lets surfaces block pen-like tipped objects and the grabbing hand in VR, extending the hardware grabbing system in Unity.
timestamp: 2026-11-16
---

# Blocking contact

This module extends the hardware grabbing system available in the [VRShared sample](https://doc.photonengine.com/arvr/current/technical-samples/fusion-vr-shared.md), to allow surfaces to block some objects with a tip (pen ,...) while also blocking the hand grabbing it.

## Contact logic

A `BlockableTip` component contains a `tip`, a child transform, determining the actual tip (the blocking "point") of the object position.

The `BlockableTip` component detects trigger contact with objects having their layer in the `blockingLayers` mask, and having an `BlockingSurface` component.

From there, the actual contact with the surface is confirmed in `IsInContact` by the local coordinates of the `tip` in the detected surface referential:

- the `BlockingSurface`'s `positiveProximityThresholds` and `negativeProximityThresholds` determine when the contact is effective.
- `x` and `y` value define the size of the surface, while the `z` value defines accepted depth of contact (the blocking effect will be along the `z` axis of the surface).
- the `BlockingSurface` max depth determines at which `z` depth the tip (and grabbing hand) should be blocked

## Tip and hand blocking

The blocking itself happens in the `FixContactPosition()` method: the component defines the target `z` position of the tip, so that the depth constraint is respected.

Then, it determines the actual `BlockableTip` gameObject position so that the tip finally reaches this target position.

And finally, the hand is moved so that the grabbing initial position is respected.

## Dependencies

- Feedback addon

## Demo

A demo scene can be found in `Assets\Photon\FusionAddons\BlockingContact\Demo\Scenes\` folder.

The scene contains a surface with a `BlockingSurface` component and a grabbable pen with a `BlockableTip`.
Please note that the pen is deliberately not functional in this demo scene.

## Download

This addon latest version is included into the [XR Addons project](https://doc.photonengine.com/arvr/current/xr-addons/fusion-industries-addons-overview.md)

## Supported topologies

- shared mode

## Changelog

- Version 2.1.1: Support for ObjectTip markers
- Version 2.1.0: Update to support new XRShared architecture
- Version 2.0.5: Modifications for Asset Store
- Version 2.0.4: Add visionOS compatibility with optional VisionOSHelpers addon's spatial grabbers support
- Version 2.0.3:
  - Add compatibility for non-grabbable blockable (useful for MX Ink pen)
  - Add useFeedback option
- Version 2.0.2: Add missing checks
- Version 2.0.1: Add string based layer mask edition for BlockableTip
- Version 2.0.0: Fusion 2.0 support
- Version 1.0.3: Improve demo scene
- Version 1.0.2: Fix because of feedback namespace modification
- Version 1.0.1: Add demo scene + add verification in BlockingContact to avoid error if feedback is not defined + add namespace
- Version 1.0.0: First release
