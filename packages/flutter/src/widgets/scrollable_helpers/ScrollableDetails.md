---
title: ScrollableDetails
slug: ScrollableDetails-class
---

Describes the aspects of a Scrollable widget to inform inherited widgets like [ScrollBehavior] for decorating or enumerate the properties of combined Scrollables, such as [TwoDimensionalScrollable].

Decorations like [GlowingOverscrollIndicator]s and [Scrollbar]s require information about the Scrollable in order to be initialized.

## 构造函数

### new

```dart
const ScrollableDetails({
  required AxisDirection direction,
  ScrollController? controller,
  ScrollPhysics? physics,
  @Deprecated(
    'Migrate to decorationClipBehavior. '
    'This property was deprecated so that its application is clearer. This clip '
    'applies to decorators, and does not directly clip a scroll view. '
    'This feature was deprecated after v3.9.0-1.0.pre.',
  )
  Clip? clipBehavior,
  Clip? decorationClipBehavior,
})
```

Creates a set of details describing the [Scrollable].

### horizontal

```dart
const ScrollableDetails.horizontal({
  bool reverse = false,
  ScrollController? controller,
  ScrollPhysics? physics,
  Clip? decorationClipBehavior,
})
```

A constructor specific to a [Scrollable] with an [Axis.horizontal].

### vertical

```dart
const ScrollableDetails.vertical({
  bool reverse = false,
  ScrollController? controller,
  ScrollPhysics? physics,
  Clip? decorationClipBehavior,
})
```

A constructor specific to a [Scrollable] with an [Axis.vertical].

## 实例属性

### clipBehavior
no setter
Deprecated getter for [decorationClipBehavior].

### controller
{@macro flutter.widgets.Scrollable.controller}

### decorationClipBehavior
{@macro flutter.material.Material.clipBehavior}

This can be used by [MaterialScrollBehavior] to clip a [StretchingOverscrollIndicator].

This [Clip] does not affect the [Viewport.clipBehavior], but is rather passed from the same value by [Scrollable] so that decorators like [StretchingOverscrollIndicator] honor the same clip.

Defaults to null.

### direction
{@macro flutter.widgets.Scrollable.axisDirection}

### physics
{@macro flutter.widgets.Scrollable.physics}

## 实例方法

### copyWith

```dart
ScrollableDetails copyWith({
  AxisDirection? direction,
  ScrollController? controller,
  ScrollPhysics? physics,
  Clip? decorationClipBehavior,
})
```

Copy the current [ScrollableDetails] with the given values replacing the current values.

