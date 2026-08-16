---
title: ImageIcon
slug: ImageIcon-class
---

一个来自 [ImageProvider]（例如 [AssetImage]）的图标。

另请参阅：

- [IconButton]，用于创建可交互的图标。
- [IconTheme]，为图标提供环境配置。
- [Icon]，用于创建基于字体字形而非图像的图标。
- [Icons]，Material 图标库。

## 构造函数

### new

```dart
const ImageIcon(
  ImageProvider? image, {
  Key? key,
  double? size,
  Color? color,
  String? semanticLabel,
  bool useOriginalColors = false,
})
```

创建一个图像图标。

[size] 和 [color] 默认使用当前 [IconTheme] 给定的值。

## 实例属性

### color

绘制图标时使用的颜色。

默认使用当前 [IconTheme] 的颜色（如果存在）。如果不存在 [IconTheme]，则默认不对图像重新着色。

如果存在当前 [IconTheme]，图像还会额外根据其不透明度进行调整。

### image

用作图标显示的图像。

该图标可以为 null，此时组件会渲染为指定 [size] 大小的空白区域。

### semanticLabel

图标的语义标签。

会被辅助技术（例如 TalkBack/VoiceOver）播报。该标签不会显示在界面上。

- [SemanticsProperties.label]，在底层 [Semantics] 组件中被设为 [semanticLabel]。

### size

图标的尺寸，单位为逻辑像素。

图标占据一个宽和高都等于 size 的正方形区域。

默认使用当前 [IconTheme] 的尺寸（如果存在）。如果不存在 [IconTheme]，或其未指定明确的尺寸，则默认为 24.0。

### useOriginalColors

是否使用图像的原始颜色进行渲染。

如果为 false（默认值），图像会通过 [BlendMode.srcIn] 将 [color]（若其为 null，则为 [IconTheme] 的颜色）与图像混合来进行着色。这是图标的标准行为。

如果为 true，颜色混合滤镜会被禁用，图像将以其原始颜色渲染。这使得诸如品牌标志之类的多色图像能够准确显示。

如果此值为 true，[color] 必须为 null。

默认值为 false。
