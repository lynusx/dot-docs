---
title: RenderAnnotatedRegion
slug: RenderAnnotatedRegion-class
---

Render object which inserts an [AnnotatedRegionLayer] into the layer tree.

See also:

- [Layer.find], for an example of how this value is retrieved.
- [AnnotatedRegionLayer], the layer this render object creates.

## 构造函数

### new

```dart
RenderAnnotatedRegion({
  required T value,
  required bool sized,
  RenderBox? child,
})
```

Creates a new [RenderAnnotatedRegion] to insert [value] into the layer tree.

If [sized] is true, the layer is provided with the size of this render object to clip the results of [Layer.find].

Neither [value] nor [sized] can be null.

## 实例属性

### sized
no setter
Whether the render object will pass its [size] to the [AnnotatedRegionLayer].

### value
no setter
A value which can be retrieved using [Layer.find].

