---
title: DisplayFeatureType
slug: DisplayFeatureType-enum
---

Type of [DisplayFeature], describing the [DisplayFeature] behaviour and if it obstructs the display.

Some types of [DisplayFeature], like [DisplayFeatureType.fold], can be reported without actually impeding drawing on the screen. They are useful for knowing where the display is bent or has a crease. The [DisplayFeature.bounds] can be 0-width in such cases.

The shape formed by the screens for types [DisplayFeatureType.fold] and [DisplayFeatureType.hinge] is called the posture and is exposed in [DisplayFeature.state]. For example, the [DisplayFeatureState.postureFlat] posture means the screens form a flat surface.

![Device with a hinge display feature](https://flutter.github.io/assets-for-api-docs/assets/hardware/display_feature_hinge.png)

![Device with a fold display feature](https://flutter.github.io/assets-for-api-docs/assets/hardware/display_feature_fold.png)

![Device with a cutout display feature](https://flutter.github.io/assets-for-api-docs/assets/hardware/display_feature_cutout.png)

## 枚举值

### unknown
[DisplayFeature] type is new and not yet known to Flutter.

### fold
A fold in the flexible screen without a physical gap.

The bounds for this display feature type indicate where the display makes a crease.

### hinge
A physical separation with a hinge that allows two display panels to fold.

### cutout
A non-displaying area of the screen, usually housing cameras or sensors.

