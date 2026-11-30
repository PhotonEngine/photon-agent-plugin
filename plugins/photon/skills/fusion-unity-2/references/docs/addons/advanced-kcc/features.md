---
title: Features
url: https://doc.photonengine.com/fusion/v2/addons/advanced-kcc/features
product: fusion
version: v2
language: en-us
description: These features are part of KCC internal implementation. Default state is defined by KCCSettings.Features and is also configurable in KCC inspector. Ac
timestamp: 2026-07-16
---

# Features

## Built-in features

These features are part of KCC internal implementation. Default state is defined by `KCCSettings.Features` and is also configurable in KCC inspector.
Active features for current fixed/render update can be modified from `IBeginMove` stage by calling `KCC.EnforceFeature()` and `KCC.SuppressFeature()`.

#### Continuous Collision Detection (CCD)

- Divides movement to smaller steps based on desired velocity.
- The maximum distance traveled in single step is 10-90% of radius and is controlled by `KCCSettings.CCDRadiusMultiplier` property.
- 75% is good in most cases, lower this value only if you have problems with KCC running through geometry.
- Before lowering `CCDRadiusMultiplier` try to increase `KCCSettings.MaxPenetrationSteps` (improves quality of depenetration).

![Continuous collision detection.](https://doc.photonengine.com/docs/img/fusion/addons/advanced-kcc/ccd-feature.jpg)

*Continuous collision detection.*

#### Prediction Correction

- Enables smooth correction of predicted position error.
- The prediction error occurs when movement is simulated differently on server compared to client. There are various sources of error - floating point error accumulation, different physics engine state, different input handling due to game state, …
- Another source of error is different result from render update predictions compared to fixed update.
- This feature affects only visual/render, data in fixed update snaps to new state received from server.
- Enforcing/Suppressing this feature takes effect at the beginning of the next render update.
- Speed of prediction correction is controlled by `KCCSettings.PredictionCorrectionSpeed`.

Following image shows character path in fixed updates (red), render updates (green) and prediction correction (yellow) in action:

![Prediction correction.](https://doc.photonengine.com/docs/img/fusion/addons/advanced-kcc/prediction-correction.jpg)

*Prediction correction.*

#### Anti-Jitter

- Enables render position distance tolerance to smooth out jitter.
- Distance is defined by `KCCSettings.AntiJitterDistance` (X for horizontal axis, Y for vertical axis).
- Higher values may introduce noticeable delay when switching move direction and character visual may not align with ground (for example after jump)

Following image shows a top-down view with KCC and Transform positions represented by points on an XZ plane.

![Anti-jitter.](https://doc.photonengine.com/docs/img/fusion/addons/advanced-kcc/anti-jitter-feature.jpg)

*Anti-jitter.*

1. Green points represent positions stored in `KCCData.TargetPosition`. These are synchronized to the `Transform` component.
2. Blue points represent positions stored only in `KCCData.TargetPosition`. Because they are inside the anti-jitter area (gray circle) of previous position, they are not synchronized to the `Transform` component => instead the old (green point) value is used.
3. When the `KCCData.TargetPosition` moves outside of the current anti-jitter area (red arrow), the area follows the point so it stays within the distance and the new position is synchronized to `Transform`.

## Feature processors

These features have separate implementation which makes them very easy to strip or replace by a different implementation.

#### Environment Processor

- Default processor packed with KCC addon.
- Defines behavior for grounded and floating state.
- Projected movement along ground tangent.
- Simple acceleration and friction model.
- Custom Gravity.
- Jump multiplier.
- Implements `IPrepareData` stage which executes 6 custom stages for fine-grained control of desired velocity (some of them are also implemented by the *Environment Processor* itself):
  - `ISetGravity` - dedicated stage to calculate `KCCData.Gravity`.
  - `ISetDynamicVelocity` - dedicated stage to calculate `KCCData.DynamicVelocity`.
  - `ISetKinematicDirection` - dedicated stage to calculate `KCCData.KinematicDirection`.
  - `ISetKinematicTangent` - dedicated stage to calculate `KCCData.KinematicTangent`.
  - `ISetKinematicSpeed` - dedicated stage to calculate `KCCData.KinematicSpeed`.
  - `ISetKinematicVelocity` - dedicated stage to calculate `KCCData.KinematicVelocity`.
- Implements `IAfterMoveStep` stage - used to recalculate properties after each move step (for example projection of kinematic velocity on ground).
- The `EnvironmentProcessor` prefab is located at `Assets\Photon\FusionAddons\KCC\Prefabs\Processors`.

![Environment Processor.](https://doc.photonengine.com/docs/img/fusion/addons/advanced-kcc/environment-processor.jpg)

*Environment Processor.*

Speed of the character is defined by this processor and can be used on scene objects to simulate behavior in various environments like water, mud, ice.

#### Step Up Processor

- Allows detection of steps (geometry which blocks horizontal movement, with walkable surface at some height).
- If a step is detected, the KCC moves upwards until it gets grounded.
- Maximum step height is defined by `Step Height`.
- Forward step check distance is controlled by `Step Depth`.
- The upward movement is equal to unapplied horizontal movement.
- The speed of upward movement is multiplied by `Step Speed` to compensate for loss of horizontal velocity.
- The `StepUpProcessor` prefab is located at `Assets\Photon\FusionAddons\KCC\Prefabs\Processors`.

![Step-Up processor.](https://doc.photonengine.com/docs/img/fusion/addons/advanced-kcc/step-up-processor.jpg)

*Step-Up processor.*

Following image shows process of detecting steps:

![Step up process.](https://doc.photonengine.com/docs/img/fusion/addons/advanced-kcc/step-up-feature.jpg)

*Step up process.*

1. Upward check when the character is blocked by an obstacle in horizontal direction.
2. Forward check to detect if the space in front of the character is collision free.
3. Ground snap check to detect if the ground is walkable.
4. The character moves upwards as long as all 3 checks pass.

#### Ground Snap Processor

- Allows keeping grounded state when the contact with ground is lost (stairs, uneven terrain).
- Pushes character closer to ground if gravity is not enough.
- Maximum snap distance is defined by `Snap Distance`.
- The movement speed towards ground is defined by `Snap Speed`.
- The `GroundSnapProcessor` prefab is located at `Assets\Photon\FusionAddons\KCC\Prefabs\Processors`.

![Ground snap processor.](https://doc.photonengine.com/docs/img/fusion/addons/advanced-kcc/ground-snap-processor.jpg)

*Ground snap processor.*

Following image shows process of ground snapping:

![Ground snap process.](https://doc.photonengine.com/docs/img/fusion/addons/advanced-kcc/ground-snap-feature.jpg)

*Ground snap process.*

The character is **virtually** pushed downwards until one of following conditions are met:

1. The character hits walkable ground => KCC keeps grounded and moves towards the ground.
2. The character hits non-walkable surface and cannot slide along it => KCC loses grounded state.
3. `Snap Distance` is reached => KCC loses grounded state.

#### Platform Processor

- Tracks platform objects and propagates position/rotation changes to KCC.
- Snaps KCC proxy to a tracked platform(s) by interpolating between world-space and platform-space.
- Each KCC must have a unique instance of `PlatformProcessor` (for example child object of a player prefab).
- Duration of transition from world-space to platform-space is defined by `PlatformSpaceTransitionDuration`.
- Duration of transition from platform-space to world-space is defined by `WorldSpaceTransitionDuration`.
- The `PlatformProcessor` prefab is located at `Assets\Photon\FusionAddons\KCC\Prefabs\Processors`.

![Platform processor.](https://doc.photonengine.com/docs/img/fusion/addons/advanced-kcc/platform-processor.jpg)

*Platform processor.*

Typical setup requires following steps:

1. Drag & drop `PlatformProcessor` prefab under your Player/KCC prefab as a child object.
2. Link the processor instance to `Processors` property in KCC settings.
3. Now the KCC will be able to track and propagate movement from all platforms.

There are some requirements and restrictions to correctly track a platform:

1. The platform object must have `NetworkObject` and `Rigidbody` (kinematic) components.
2. The platform script must implement `IPlatform` interface.
3. The platform script be a KCC processor.
4. In host mode, movement of the platform must be predicted on all (server and clients).
5. Execution order of the platform script must be lower than `PlatformProcessor` so it's executed first.

Following code shows an example of a platform script:

```csharp
[DefaultExecutionOrder(-1000)]
[RequireComponent(typeof(Rigidbody))]
public sealed class PlatformMovement : NetworkTRSPProcessor, IPlatform, IBeforeAllTicks
{
    public Transform Transform;
    public Rigidbody Rigidbody;

    public override void Spawned()
    {
        // Enable simulation also for proxy object.
        Runner.SetIsSimulated(Object, true);
    }

    public override void FixedUpdateNetwork()
    {
        CalculateNextState(out Vector3 nextPosition, out Quaternion nextRotation);

        // Set network state of NetworkTRSP.
        State.Position = nextPosition;
        State.Rotation = nextRotation;
        
        // Update engine components.
        Transform.position = nextPosition;
        Transform.rotation = nextRotation;
        Rigidbody.position = nextPosition;
    }

    public override void Render()
    {
        CalculateNextState(out Vector3 nextPosition, out Quaternion nextRotation);
        
        // Update only engine components, do not store in network state.
        Transform.position = nextPosition;
        Transform.rotation = nextRotation;
        Rigidbody.position = nextPosition;
    }

    void IBeforeAllTicks.BeforeAllTicks(bool resimulation, int tickCount)
    {
        // Restore state of the object before simulation.
        Transform.SetPositionAndRotation(State.Position, State.Rotation);
        Rigidbody.position = State.Position;
    }

    private void CalculateNextState(out Vector3 nextPosition, out Quaternion nextRotation)
    {
        nextPosition = State.Position;
        nextRotation = State.Rotation;
        
        // Movement based on waypoints, AnimationClip, ...
    }
}
```

It is crucial to respect execution order (`IPlatform` => `PlatformProcessor` => `Player` => `KCC`) to get smooth and error-free movement propagation:

1. Update of all `IPlatform` scripts - calculating new position/rotation values and updating `Transform` and `Rigidbody` components.
2. Update of all `PlatformProcessor` scripts - processing of all tracked `IPlatform` objects, propagation of their `Transform` changes since last update to KCC `Transform` and `KCCData`. After this step all platforms are processed and characters moved.
3. Update of all `Player` scripts - settings input values for `KCC` movement.
4. Update of all `KCC` scripts - predicted movement and interpolation.

The process above ensures that any KCC moves and collides with most up-to-date state of platforms and other KCCs.

⚠️ Platform examples can be found in [Sample Project](sample-project.md).
