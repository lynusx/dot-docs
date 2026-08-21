---
title: PaintValueIndicator
slug: PaintValueIndicator-typedef
---

```dart
typedef PaintValueIndicator =
    void Function(PaintingContext context, Offset offset)
```

[Slider] 使用此回调在覆盖层上绘制数值指示器。

由于数值指示器是绘制在 Overlay 上的，此方法会在出现于 [Overlay] 中的 [RenderBox] 里绘制数值指示器。
