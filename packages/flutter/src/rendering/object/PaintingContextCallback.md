---
title: PaintingContextCallback
slug: PaintingContextCallback-typedef
---

```dart
typedef PaintingContextCallback =
    void Function(PaintingContext context, Offset offset)
```

用于向 [PaintingContext] 绘制内容的函数签名。

`offset` 参数是从 [PaintingContext.canvas] 坐标系的原点到被调用方坐标系的偏移量。

[PaintingContext] 的许多方法都会用到此签名。
