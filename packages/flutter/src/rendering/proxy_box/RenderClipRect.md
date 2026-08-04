---
title: RenderClipRect
slug: RenderClipRect-class
---

Clips its child using a rectangle.

By default, [RenderClipRect] prevents its child from painting outside its bounds, but the size and location of the clip rect can be customized using a custom [clipper].

## 构造函数

### new

```dart
RenderClipRect({
  RenderBox? child,
  CustomClipper<T>? clipper,
  Clip clipBehavior,
})
```

Creates a rectangular clip.

If [clipper] is null, the clip will match the layout size and position of the child.

If [clipBehavior] is [Clip.none], no clipping will be applied.

