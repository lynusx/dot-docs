---
title: DebugPaintCallback
slug: DebugPaintCallback-typedef
---

```dart
typedef DebugPaintCallback =
    void Function(
      PaintingContext context,
      Offset offset,
      RenderView renderView,
    )
```

用于在给定 [RenderView] 之上绘制调试叠加层的回调。

由 [RenderView.debugAddPaintCallback] 和 [RenderView.debugRemovePaintCallback] 使用。
