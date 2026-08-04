---
title: ViewConfiguration
slug: ViewConfiguration-class
---

The layout constraints for the root render object.

## 构造函数

### new

```dart
const ViewConfiguration({
  BoxConstraints physicalConstraints = const BoxConstraints(
    maxWidth: 0,
    maxHeight: 0,
  ),
  BoxConstraints logicalConstraints = const BoxConstraints(
    maxWidth: 0,
    maxHeight: 0,
  ),
  double devicePixelRatio = 1.0,
})
```

Creates a view configuration.

By default, the view has [logicalConstraints] and [physicalConstraints] with all dimensions set to zero (i.e. the view is forced to [Size.zero]) and a [devicePixelRatio] of 1.0.

[ViewConfiguration.fromView] is a more convenient way for deriving a [ViewConfiguration] from a given [ui.FlutterView].

### fromView

```dart
ViewConfiguration.fromView(ui.FlutterView view)
```

Creates a view configuration for the provided [ui.FlutterView].

## 实例属性

### devicePixelRatio
The pixel density of the output surface.

### logicalConstraints
The constraints of the output surface in logical pixel.

The constraints are passed to the child of the root render object.

### physicalConstraints
The constraints of the output surface in physical pixel.

These constraints are enforced in [toPhysicalSize] when translating the logical size of the root render object back to physical pixels for the [ui.FlutterView.render] method.

## 实例方法

### shouldUpdateMatrix

```dart
bool shouldUpdateMatrix(ViewConfiguration oldConfiguration)
```

Returns whether [toMatrix] would return a different value for this configuration than it would for the given `oldConfiguration`.

### toMatrix

```dart
Matrix4 toMatrix()
```

Creates a transformation matrix that applies the [devicePixelRatio].

The matrix translates points from the local coordinate system of the app (in logical pixels) to the global coordinate system of the [ui.FlutterView] (in physical pixels).

### toPhysicalSize

```dart
Size toPhysicalSize(Size logicalSize)
```

Transforms the provided [Size] in logical pixels to physical pixels.

The [ui.FlutterView.render] method accepts only sizes in physical pixels, but the framework operates in logical pixels. This method is used to transform the logical size calculated for a [RenderView] back to a physical size suitable to be passed to [ui.FlutterView.render].

By default, this method just multiplies the provided [Size] with the [devicePixelRatio] and constraints the results to the [physicalConstraints].

