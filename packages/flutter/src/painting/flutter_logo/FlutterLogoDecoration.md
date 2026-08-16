---
title: FlutterLogoDecoration
slug: FlutterLogoDecoration-class
---

一个不可变的对象，描述如何绘制 Flutter 的 logo。

## 构造函数

### new

```dart
const FlutterLogoDecoration({
  Color textColor = const Color(0xFF757575),
  FlutterLogoStyle style = FlutterLogoStyle.markOnly,
  EdgeInsets margin = EdgeInsets.zero,
})
```

创建一个用于绘制 Flutter logo 的 decoration。

[style] 控制是否绘制以及在何处绘制 "Flutter" 标签文字。如果显示该文字，则由 [textColor] 控制标签文字的颜色。

## 静态方法

### lerp

```dart
FlutterLogoDecoration? lerp(
  FlutterLogoDecoration? a,
  FlutterLogoDecoration? b,
  double t,
)
```

在两个 Flutter logo 描述之间进行线性插值。

会以连续的方式对颜色和样式同时进行插值。

如果两个值都为 null，则返回 null；否则返回一个非空值。如果其中一个值为 null，则结果通过缩放另一个值的不透明度和 [margin] 得到。

{@macro dart.ui.shadow.lerp}

另请参阅：

- [Decoration.lerp]，用于在任意 decoration 之间进行插值。

## 实例属性

### margin

logo 距容器边缘的内缩距离。

### style

是否绘制以及在何处绘制 "Flutter" 文字。默认情况下只绘制 logo 本身。

### textColor

用于在 logo 上绘制 "Flutter" 文字的颜色，仅当 [style] 为 [FlutterLogoStyle.horizontal] 或 [FlutterLogoStyle.stacked] 时生效。

如果条件允许，应在白色背景上使用默认颜色（一种中灰色）。
</content>
