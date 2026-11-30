---
title: Quickstart
url: https://doc.photonengine.com/fusion/v2/addons/interest-management/quickstart
product: fusion
version: v2
language: en-us
description: "The easiest way to integrate Interest Management addon is to add components directly on your player object/prefab: Individual components are described"
timestamp: 2026-06-11
---

# Quickstart

The easiest way to integrate Interest Management addon is to add components directly on your player object/prefab:

1. Open your player object/prefab.
2. Select root game object and add `PlayerInterestManager` component.

![Add PlayerInterestManager](https://doc.photonengine.com/docs/img/fusion/addons/interest-management/quickstart-1.jpg)

*Add PlayerInterestManager*

3. Add `PlayerInterestView` component and link it to the `Interest View` property on `PlayerInterestManager`.

![Add PlayerInterestView](https://doc.photonengine.com/docs/img/fusion/addons/interest-management/quickstart-2.jpg)

*Add PlayerInterestView*

4. Add `InterestSphere` component and add it to the `Shapes` property on `PlayerInterestView`.

![Add InterestSphere](https://doc.photonengine.com/docs/img/fusion/addons/interest-management/quickstart-3.jpg)

*Add InterestSphere*

5. Enable `Draw Interest Cells` on `PlayerInterestManager` to see interest cells preview in Scene view.

![Enable Draw Interest Cells](https://doc.photonengine.com/docs/img/fusion/addons/interest-management/quickstart-4.jpg)

*Enable Draw Interest Cells*

6. Congratulations! You've just finished basic integration of **Interest Management** addon.

Individual components are described in detail in the [Architecture](architecture.md) section.

💡For more examples and step-by-step explanations please check the [Sample Project](sample-project.md).
