---
title: Creating Character
url: https://doc.photonengine.com/fusion/v2/addons/advanced-kcc/creating-character
product: fusion
version: v2
language: en-us
description: "The easiest way to create custom character is to create a prefab variant from default KCC prefab: Following example code sets character look rotation"
timestamp: 2026-07-16
---

# Creating Character

## KCC prefab variant

The easiest way to create custom character is to create a prefab variant from default `KCC` prefab:

1. Right click on `KCC` prefab (in `Assets/Photon/FusionAddons/KCC/Prefabs`).
2. Select `Create > Prefab Variant`.

![Create KCC prefab variant](https://doc.photonengine.com/docs/img/fusion/addons/advanced-kcc/create-prefab-variant.jpg)

*Create KCC prefab variant*

3. Configure `KCC` settings (radius, height, collision mask, ...) if needed. More details in [KCC Settings](data-layer.md#kcc-settings) section.

![Configure KCC prefab variant](https://doc.photonengine.com/docs/img/fusion/addons/advanced-kcc/configure-prefab-variant.jpg)

*Configure KCC prefab variant*

4. Replace capsule visual with your own visual, add custom components.
5. The character is ready for use. Continue with [Moving the character](creating-character.md#moving-the-character)

## Creating character from scratch

1. Create a new player prefab.

![Create player prefab](https://doc.photonengine.com/docs/img/fusion/addons/advanced-kcc/create-player-prefab.jpg)

*Create player prefab*

2. Add `NetworkObject`, `Rigidbody` and `KCC` components to the root game object.

![Add components to player prefab](https://doc.photonengine.com/docs/img/fusion/addons/advanced-kcc/add-kcc-components.jpg)

*Add components to player prefab*

3. Enable `Is Kinematic` option on `Rigidbody` component.
4. Configure `KCC` settings (radius, height, collision mask, ...) if needed. More details in [KCC Settings](data-layer.md#kcc-settings) section.

![Configure player prefab](https://doc.photonengine.com/docs/img/fusion/addons/advanced-kcc/configure-player-prefab.jpg)

*Configure player prefab*

5. Link default processors in `KCC` settings. They are located in `Assets/Photon/FusionAddons/KCC/Prefabs`.

![Link processors](https://doc.photonengine.com/docs/img/fusion/addons/advanced-kcc/link-default-processors.jpg)

*Link processors*

6. Add visual and other components.
7. The character is ready for use. Continue with [Moving the character](creating-character.md#moving-the-character)

## Moving the character

Following example code sets character look rotation and input direction for `KCC` which is later processed by `EnvironmentProcessor`.

```csharp
public override void FixedUpdateNetwork()
{
    if (Runner.TryGetInputForPlayer(Object.InputAuthority, out BasicInput input) == true)
    {
        // Apply look rotation delta. This propagates to Transform component immediately.
        KCC.AddLookRotation(input.LookRotationDelta);

        // Set world space input direction. This value is processed later when KCC executes its FixedUpdateNetwork().
        // By default the value is processed by EnvironmentProcessor - which defines base character speed, handles acceleration/friction, gravity and many other features.
        Vector3 inputDirection = KCC.Data.TransformRotation * new Vector3(input.MoveDirection.x, 0.0f, input.MoveDirection.y);
        KCC.SetInputDirection(inputDirection);
    }
}
```

It is also possible to skip processors completely and just set the velocity using `KCC.SetKinematicVelocity(Vector3 velocity);`.

More movement code examples can be found in [Sample Project](sample-project.md).
