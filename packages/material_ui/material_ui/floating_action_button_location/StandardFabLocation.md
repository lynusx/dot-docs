---
title: StandardFabLocation
slug: StandardFabLocation-class
---

A base class that simplifies building [FloatingActionButtonLocation]s when used with mixins [FabTopOffsetY], [FabFloatOffsetY], [FabDockedOffsetY], [FabStartOffsetX], [FabCenterOffsetX], [FabEndOffsetX], and [FabMiniOffsetAdjustment].

A subclass of [FloatingActionButtonLocation] which implements its [getOffset] method using three other methods: [getOffsetX], [getOffsetY], and [isMini].

Different mixins on this class override different methods, so that combining a set of mixins creates a floating action button location.

For example: the location [FloatingActionButtonLocation.miniEndTop] is based on a class that extends [StandardFabLocation] with mixins [FabMiniOffsetAdjustment], [FabEndOffsetX], and [FabTopOffsetY].

You can create your own subclass of [StandardFabLocation] to implement a custom [FloatingActionButtonLocation].

<callout-box>

This is an example of a user-defined [FloatingActionButtonLocation].

The example shows a [Scaffold] with an [AppBar], a [BottomAppBar], and a [FloatingActionButton] using a custom [FloatingActionButtonLocation].

The new [FloatingActionButtonLocation] is defined by extending [StandardFabLocation] with two mixins, [FabEndOffsetX] and [FabFloatOffsetY], and overriding the [getOffsetX] method to adjust the FAB's x-coordinate, creating a [FloatingActionButtonLocation] slightly different from [FloatingActionButtonLocation.endFloat].

{@macro material_ui.dartpad_guide}

{@example /example/lib/floating_action_button_location/standard_fab_location.0.dart#body}

</callout-box>

## 构造函数

### new

```dart
const StandardFabLocation()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例方法

### getOffsetX

```dart
double getOffsetX(
  ScaffoldPrelayoutGeometry scaffoldGeometry,
  double adjustment,
)
```

Obtains the x-offset to place the [FloatingActionButton] based on the [Scaffold]'s layout.

Used by [getOffset] to compute its x-coordinate.

### getOffsetY

```dart
double getOffsetY(
  ScaffoldPrelayoutGeometry scaffoldGeometry,
  double adjustment,
)
```

Obtains the y-offset to place the [FloatingActionButton] based on the [Scaffold]'s layout.

Used by [getOffset] to compute its y-coordinate.

### isMini

```dart
bool isMini()
```

A function returning whether this [StandardFabLocation] is optimized for mini [FloatingActionButton]s.
