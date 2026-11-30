---
title: Known Problems
url: https://doc.photonengine.com/fusion/v2/addons/advanced-kcc/known-problems
product: fusion
version: v2
language: en-us
description: "Known problems of the Fusion 2 Advanced KCC addon: ghost collisions with convex mesh colliders and terrain tree collisions, their causes and available fixes."
timestamp: 2025-08-05
---

# Known Problems

## Ghost collisions

Status: ✅ Resolved

Sometimes the KCC stucks when colliding with `MeshCollider` with `Convex` option enabled, even on flat surface. This is caused by incorrect penetration vector and is fixed in Unity 2023.2. Link to [Unity Issue Tracker](https://issuetracker.unity3d.com/issues/physics-dot-computepenetration-detects-a-collision-with-capsulecollider-if-meshcollider-convex-is-enabled-when-there-is-no-collision).

There are 2 possible solutions:

1. Disable `Convex` toggle on the `MeshCollider`. Optionally create a separate mesh collider which will be used instead of the original mesh.
2. Enable `Suppress Convex Mesh Colliders` in [KCC Settings](data-layer.md#kcc_settings), this will automatically use the non-convex shape for collisions at runtime.

## Terrain trees

Status: ✅ Resolved in KCC 2.0.11

By default `UnityEngine.Physics.ComputePenetration()` returns incorrect penetration vector for `TerrainCollider` when the KCC overlaps trees, completely ignoring them.
The KCC addon has `TerrainTreeProcessor` which resolves collisions with terrain tree colliders by running extra capsule-cast after move step.
