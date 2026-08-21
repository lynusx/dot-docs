---
title: PaintRangeValueIndicator
slug: PaintRangeValueIndicator-typedef
---

```dart
typedef PaintRangeValueIndicator =
    void Function(PaintingContext context, Offset offset)
```

[RangeSlider] 使用此回调在 overlay 上绘制值指示器。由于值指示器绘制在 Overlay 上，此方法会在出现在 [Overlay] 中的 [RenderBox] 内绘制值指示器。
