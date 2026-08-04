---
title: DisplayFeatureState
slug: DisplayFeatureState-enum
---

State of the display feature, which contains information about the posture for foldable features.

The posture is the shape made by the parts of the flexible screen or physical screen panels. They are inspired by and similar to [Android Postures](https://developer.android.com/guide/topics/ui/foldables#postures).

- For [DisplayFeatureType.fold]s & [DisplayFeatureType.hinge]s, the state is the posture.
- For [DisplayFeatureType.cutout]s, the state is not used and has the [DisplayFeatureState.unknown] value.

## 枚举值

### unknown
The display feature is a [DisplayFeatureType.cutout] or this state is new and not yet known to Flutter.

### postureFlat
The foldable device is completely open.

The screen space that is presented to the user is flat.

### postureHalfOpened
Fold angle is in an intermediate position between opened and closed state.

There is a non-flat angle between parts of the flexible screen or between physical screen panels such that the screens start to face each other.

