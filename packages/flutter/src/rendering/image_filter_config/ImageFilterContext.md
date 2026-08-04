---
title: ImageFilterContext
slug: ImageFilterContext-class
---

Context information provided when resolving an [ImageFilterConfig].

See also:
- [ImageFilterConfig.resolve], which takes an instance of this class to create a [ui.ImageFilter].

## 构造函数

### new

```dart
const ImageFilterContext({required ui.Rect bounds})
```

Creates an [ImageFilterContext].

## 实例属性

### bounds
The bounds to apply the filter in the local coordinate space.

Specified in the canvas's current coordinate space and affected by the current transform. The bounds may not be axis-aligned in final canvas coordinates.

Typically the bounds of the widget or render object applying the filter.

