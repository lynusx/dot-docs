---
title: FlutterLogo
slug: FlutterLogo-class
---

以组件形式呈现的 Flutter logo。此组件会遵循 [IconTheme] 的设置。有关 Flutter logo 使用规范，请访问 https://flutter.dev/brand。

{@youtube 560 315 https://www.youtube.com/watch?v=aAmP-WcI6dg}

另请参阅：

- [IconTheme]，为图标提供环境配置。
- [Icon]，用于显示 Material Design 图标库中的图标。
- [ImageIcon]，用于显示来自 [AssetImage] 或其他 [ImageProvider] 的图标。

## 构造函数

### new

```dart
const FlutterLogo({
  Key? key,
  double? size,
  Color textColor = const Color(0xFF757575),
  FlutterLogoStyle style = FlutterLogoStyle.markOnly,
  Duration duration = const Duration(milliseconds: 750),
  Curve curve = Curves.fastOutSlowIn,
})
```

创建一个绘制 Flutter logo 的组件。

[size] 默认取当前 [IconTheme] 给出的值。

[textColor]、[style]、[duration] 和 [curve] 参数都不能为 null。

## 实例属性

### curve

当 [style] 或 [textColor] 发生变化时，logo 动画所使用的曲线。

### duration

当 [style] 或 [textColor] 属性发生变化时，动画所持续的时间。

### size

logo 的尺寸，以逻辑像素为单位。

logo 会被适配到这个尺寸的正方形内。

默认值为当前 [IconTheme] 的尺寸（如果存在的话）。如果不存在 [IconTheme]，或者其未指定明确的尺寸，则默认值为 24.0。

### style

是否绘制 "Flutter" 文字以及绘制在何处。默认情况下只绘制 logo 本身。

### textColor

当 [style] 为 [FlutterLogoStyle.horizontal] 或 [FlutterLogoStyle.stacked] 时，用于绘制 logo 上 "Flutter" 文字的颜色。

如果条件允许，应在白色背景上使用默认值（一种中灰色）。
