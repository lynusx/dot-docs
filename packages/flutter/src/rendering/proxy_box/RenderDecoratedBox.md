---
title: RenderDecoratedBox
slug: RenderDecoratedBox-class
---

Paints a [Decoration] either before or after its child paints.

## 构造函数

### new

```dart
RenderDecoratedBox({
  required Decoration decoration,
  DecorationPosition position = DecorationPosition.background,
  ImageConfiguration configuration = ImageConfiguration.empty,
  RenderBox? child,
})
```

Creates a decorated box.

The [decoration], [position], and [configuration] arguments must not be null. By default the decoration paints behind the child.

The [ImageConfiguration] will be passed to the decoration (with the size filled in) to let it resolve images.

## 实例属性

### configuration
no setter
The settings to pass to the decoration when painting, so that it can resolve images appropriately. See [ImageProvider.resolve] and [BoxPainter.paint].

The [ImageConfiguration.textDirection] field is also used by direction-sensitive [Decoration]s for painting and hit-testing.

### decoration
no setter
What decoration to paint.

Commonly a [BoxDecoration].

### position
no setter
Whether to paint the box decoration behind or in front of the child.

