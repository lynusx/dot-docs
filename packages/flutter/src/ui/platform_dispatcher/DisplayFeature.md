---
title: DisplayFeature
slug: DisplayFeature-class
---

Area of the display that may be obstructed by a hardware feature.

This is populated only on Android.

The [bounds] are measured in logical pixels. On devices with two screens the coordinate system starts with (0,0) in the top-left corner of the left or top screen and expands to include both screens and the visual space between them.

The [type] describes the behaviour and if [DisplayFeature] obstructs the display. For example, [DisplayFeatureType.hinge] and [DisplayFeatureType.cutout] both obstruct the display, while [DisplayFeatureType.fold] does not.

![Device with a hinge display feature](https://flutter.github.io/assets-for-api-docs/assets/hardware/display_feature_hinge.png)

![Device with a fold display feature](https://flutter.github.io/assets-for-api-docs/assets/hardware/display_feature_fold.png)

![Device with a cutout display feature](https://flutter.github.io/assets-for-api-docs/assets/hardware/display_feature_cutout.png)

The [state] contains information about the posture for foldable features ([DisplayFeatureType.hinge] and [DisplayFeatureType.fold]). The posture is the shape of the display, for example [DisplayFeatureState.postureFlat] or [DisplayFeatureState.postureHalfOpened]. For [DisplayFeatureType.cutout], the state is not used and has the [DisplayFeatureState.unknown] value.

## 实例属性

### bounds
The area of the flutter view occupied by this display feature, measured in logical pixels.

On devices with two screens, the Flutter view spans from the top-left corner of the left or top screen to the bottom-right corner of the right or bottom screen, including the visual area occupied by any display feature. Bounds of display features are reported in this coordinate system.

For example, on a dual screen device in portrait mode:

- [Rect.left] gives you the size of left screen, in logical pixels.
- [Rect.right] gives you the size of the left screen + the hinge width.

### state
Posture of display feature, which is populated only for folds and hinges.

For cutouts, this is [DisplayFeatureState.unknown]

### type
Type of display feature, e.g. hinge, fold, cutout.

