---
title: debugPaintPadding
slug: debugPaintPadding-function
---

```dart
void debugPaintPadding(
  Canvas canvas,
  Rect outerRect,
  Rect? innerRect, {
  double outlineWidth = 2.0,
})
```

绘制一张图示，将给定区域展示为内边距。

`innerRect` 参数表示子组件（如果存在）的位置。

当 `innerRect` 为 null 时，此方法会用灰色绘制整个 `outerRect`，表示间距（_spacing_）。

当 `innerRect` 非 null 时，此方法会用青绿色在 `innerRect` 周围绘制内边距区域，并为内部区域绘制一条实心轮廓线。

当 [debugPaintSizeEnabled] 为 true 时，[RenderPadding.debugPaintSize] 会使用此方法。
