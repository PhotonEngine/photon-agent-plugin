---
title: Sticky Notes
url: https://doc.photonengine.com/fusion/v2/industries-samples/industries-addons/fusion-industries-addons-stickynotes
product: fusion
version: v2
language: en-us
description: "Sticky Notes addon provides a networked sticky note dispenser for Unity XR apps: draw with a pen, change colors, snap notes to magnetic surfaces with Fusion."
timestamp: 2026-11-16
---

# Sticky Notes

This addon provides a ready to use sticky notes dispenser.
A pen can be used to modify the sticky note texture, and each sticky note can be snapped to a magnetic surface.

![Fusion Sticky Notes](https://doc.photonengine.com/docs/img/fusion/v2/samples/industries/industries-addons/stickynotes.png)

*Fusion Sticky Notes*

The drawing itself is handled by the [TextureDrawing addon](https://doc.photonengine.com/arvr/current/xr-addons/content-sync/fusion-industries-addons-texturedrawing.md), while the sticky aspect is dealed with the [Magnets addon](https://doc.photonengine.com/arvr/current/xr-addons/tools/fusion-industries-addons-magnets.md)

## StickyNoteDispenser

`StickyNoteDispenser` is in charge to spawn a sticky note prefab when the user grab/ungrab the sticky note sample (uneditable) located on the dispenser.
It is a subclass of the XRShared `GrabbablePrefabSpawner` class, that spawns an object when a reference grabbable is moved far enough.

It overrides the `Awake()` & `ResetReferencePose()` methods in to order to call the `MoveStickyNote()` function when a sticky note is spawned, to animate the reference grabbable after it returns to its default position, to give the impression a new post-it is printed.

## StickyNoteColorSelection

`StickyNoteColorSelection` is in charge of synchronizing the sticky note background color. It is a subclass of the XRShared's `GrabbableColorSelection` class, that is a generic purpose color changing and synchronization class.

This class stores the color in the networked variable `CurrentColor`.
The `CheckColorModification()` method is called during the `FixedUpdateNetwork()` to check if the local user used the joystick to change the sticky note color.
In this case, `ChangeColor()` updates the networked variable `CurrentColor`.
So, `OnColorChanged()` is called on all players thanks to the `ChangeDetector`.
Then, the `ApplyColorChange()` override here updates the sticky note texture.

The default sticky note color will be the first of the `colorList`.

## StickyNote prefab

In addition to the usual components required for a networked grabbable object, this prefab contains :

- `StickyNoteColorSelection` to manage the sticky note color,
- `MagnetPoint` from the `Magnets` addon to stick the note on a magnetic surface,
- `TextureDrawing` & `TextureSurface` to manage the sticky note texture,
- `LayerSetter` & `Blocking surface` on the `DrawerContactzone` object to set the layer and prevent the pencil from passing through the note

For a more complex prefab with a text layer, take a look at the [Meeting](https://doc.photonengine.com/arvr/current/use-case-samples/fusion-meeting.md) sample.

## Dependencies

- [TextureDrawing](https://doc.photonengine.com/arvr/current/xr-addons/content-sync/fusion-industries-addons-texturedrawing.md) addon
- [BlockingContact](https://doc.photonengine.com/arvr/current/xr-addons/ux/fusion-industries-addons-blocking-contact.md)  addon
- [Magnets](https://doc.photonengine.com/arvr/current/xr-addons/tools/fusion-industries-addons-magnets.md) addon

## Demo

A demo scene can be found in the `Assets\Photon\FusionAddons\StickyNotes\Demo\Scenes\` folder.

## Download

This addon latest Version is included into the [XR Addons project](https://doc.photonengine.com/arvr/current/xr-addons/fusion-industries-addons-overview.md)

## Supported topologies

- shared mode

## Changelog

- Version 2.1.1: Improved sample prefabs to add bounding box and a minimap (interaction-less) version
- Version 2.1.0: Update to support new XRShared architecture
- Version 2.0.2: Update demo scene to be compatible with Magnet v2.2.0
- Version 2.0.1: Prefab update for compatibility with Sticky notes samples
- Version 2.0.0: First release
