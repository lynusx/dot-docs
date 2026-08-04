---
title: InteractiveInkFeatureFactory
slug: InteractiveInkFeatureFactory-class
---

An encapsulation of an [InteractiveInkFeature] constructor used by [InkWell], [InkResponse], and [ThemeData].

Interactive ink feature implementations should provide a static const `splashFactory` value that's an instance of this class. The `splashFactory` can be used to configure an [InkWell], [InkResponse] or [ThemeData].

See also:

- [InkSplash.splashFactory]
- [InkRipple.splashFactory]

## 构造函数

### new

```dart
const InteractiveInkFeatureFactory()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

Subclasses should provide a const constructor.

## 实例方法

### create

```dart
InteractiveInkFeature create({
  required MaterialInkController controller,
  required RenderBox referenceBox,
  required Offset position,
  required Color color,
  required TextDirection textDirection,
  bool containedInkWell = false,
  RectCallback? rectCallback,
  BorderRadius? borderRadius,
  ShapeBorder? customBorder,
  double? radius,
  VoidCallback? onRemoved,
})
```

The factory method.

Subclasses should override this method to return a new instance of an [InteractiveInkFeature].

