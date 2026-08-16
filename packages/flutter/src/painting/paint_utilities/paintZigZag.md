---
title: paintZigZag
slug: paintZigZag-function
---

```dart
void paintZigZag(
  Canvas canvas,
  Paint paint,
  Offset start,
  Offset end,
  int zigs,
  double width,
)
```

在两点之间绘制一条线，该线沿着连接这两点的直线来回斜向穿插。

该线会与连接线相交 `zigs - 1` 次。

如果 `zigs` 为 1，则会绘制一个三角形的两条边，从 `start` 到 `end`，第三个点与该连接线垂直距离为 `width`。

如果 `width` 为正值，面向 `end` 点时，第一个 `zig` 会位于 `start` 点的左侧。要反转锯齿方向，可传入负值的 `width`。

该线使用提供的 `paint` 在提供的 `canvas` 上绘制。
