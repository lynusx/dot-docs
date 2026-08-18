---
title: ScaffoldFeatureController
slug: ScaffoldFeatureController-class
---

An interface for controlling a feature of a [Scaffold].

Commonly obtained from [ScaffoldMessengerState.showSnackBar] or [ScaffoldState.showBottomSheet].

## 实例属性

### close

Remove the feature (e.g., bottom sheet, snack bar, or material banner) from the scaffold.

### closed

no setter
Completes when the feature controlled by this object is no longer visible.

### setState

Mark the feature (e.g., bottom sheet or snack bar) as needing to rebuild.
