---
title: LinearBorderEdge
slug: LinearBorderEdge-class
---

定义 [LinearBorder] 某条边的相对大小和对齐方式。

[LinearBorder] 将盒状轮廓定义为零到四条边，每条边都渲染为一条单独的线。这些线的宽度和颜色由 [LinearBorder.side] 定义。

每条线的长度由 [size] 定义，其取值介于 0.0 到 1.0（默认值）之间，表示该长度占盒状边长度的百分比。

当 [size] 小于 1.0 时，该线会根据 [alignment] 在可用空间内对齐，[alignment] 的取值介于 -1.0 到 1.0 之间。默认值为 0.0，表示居中对齐；-1.0 表示在"起始端"对齐；1.0 表示在"结束端"对齐。起始端和结束端的具体含义取决于当前的 [TextDirection]，参见 [Directionality]。

## 构造函数

### new

```dart
const LinearBorderEdge({double size = 1.0, double alignment = 0.0})
```

定义 [LinearBorder] 的一条边。

[size] 和 [alignment] 的取值必须分别介于 0.0 到 1.0 之间，以及 -1.0 到 1.0 之间。

## 静态方法

### lerp

```dart
LinearBorderEdge? lerp(
  LinearBorderEdge? a,
  LinearBorderEdge? b,
  double t,
)
```

在两个 [LinearBorder] 之间进行线性插值。

如果 `a` 和 `b` 都为 null，则返回 null。如果 `a` 为 null，则插值方向趋向 `b`，[size] 从 0.0 变化到 `b.size`。如果 `b` 为 null，则从 `a` 出发进行插值，size 从 `a.size` 变化到零。否则，会同时对两个值进行插值。

## 实例属性

### alignment

一个介于 -1.0 到 1.0 之间的值，定义当 [size] 小于 1.0 时，边如何相对于对应的盒状边进行对齐。

- -1.0，表示朝"起始端"方向对齐。对于 [TextDirection.ltr] 是左侧，对于 [TextDirection.rtl] 是右侧。
- 0.0，表示居中对齐。
- 1.0，表示朝"结束端"方向对齐。对于 [TextDirection.ltr] 是右侧，对于 [TextDirection.rtl] 是左侧。

### size

一个介于 0.0 到 1.0 之间的值，定义该边长度占对应盒状边长度的百分比。默认值为 1.0。
