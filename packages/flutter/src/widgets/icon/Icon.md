---
title: Icon
slug: Icon-class
---

一个图形化图标组件，使用由 [IconData] 描述的字体中的字形来绘制，例如 Material 中在 [Icons] 里预定义的那些 [IconData]。

图标本身不可交互。若需要可交互的图标，可考虑使用 Material 的 [IconButton]。

使用 [Icon] 时，环境中必须存在一个 [Directionality] 组件。通常这会由 [WidgetsApp] 或 [MaterialApp] 自动引入。

该组件假定渲染出的图标是正方形的。非正方形的图标可能渲染不正确。

{@tool snippet}

此示例展示了如何创建一个包含不同颜色和尺寸 [Icon] 的 [Row]。第一个 [Icon] 使用了 [semanticLabel]，以便在 TalkBack、VoiceOver 等无障碍模式下播报。

![The following code snippet would generate a row of icons consisting of a pink heart, a green musical note, and a blue umbrella, each progressively bigger than the last.](https://flutter.github.io/assets-for-api-docs/assets/widgets/icon.png)

```dart
const Row(
  mainAxisAlignment: MainAxisAlignment.spaceAround,
  children: <Widget>[
    Icon(
      Icons.favorite,
      color: Colors.pink,
      size: 24.0,
      semanticLabel: 'Text to announce in accessibility modes',
    ),
    Icon(
      Icons.audiotrack,
      color: Colors.green,
      size: 30.0,
    ),
    Icon(
      Icons.beach_access,
      color: Colors.blue,
      size: 36.0,
    ),
  ],
)
```

{@end-tool}

See also:

- [IconButton]，用于创建可交互的图标。
- [Icons]，列出了可与此类配合使用的 Material 图标。
- [IconTheme]，为图标提供环境配置。
- [ImageIcon]，用于显示来自 [AssetImage] 或其他 [ImageProvider] 的图标。

## 构造函数

### new

```dart
const Icon(
  IconData? icon, {
  Key? key,
  double? size,
  double? fill,
  double? weight,
  double? grade,
  double? opticalSize,
  Color? color,
  List<Shadow>? shadows,
  String? semanticLabel,
  TextDirection? textDirection,
  bool? applyTextScaling,
  BlendMode? blendMode,
  FontWeight? fontWeight,
})
```

创建一个图标。

## 实例属性

### applyTextScaling

是否使用环境中 [MediaQuery] 的 [TextScaler] 来缩放该组件的尺寸。

当图标与某段文本相关联时，这一点尤其有用，因为如果只缩放文本而不缩放图标，会导致界面显得不协调。

默认值取自最近的 [IconTheme] 的 [IconThemeData.applyTextScaling]。

### blendMode

应用于图标前景的 [BlendMode]。

默认值为 [BlendMode.srcOver]

### color

绘制图标时使用的颜色。

默认值取自最近的 [IconTheme] 的 [IconThemeData.color]。

该颜色（无论是在此处显式指定，还是从 [IconTheme] 获取）还会进一步受到最近的 [IconTheme] 的 [IconThemeData.opacity] 的调整。

{@tool snippet}
通常会使用 Material Design 的颜色，如下所示：

```dart
Icon(
  Icons.widgets,
  color: Colors.blue.shade400,
)
```

{@end-tool}

### fill

绘制图标时使用的填充度。

要求底层图标字体支持 `FILL` [FontVariation] 轴，否则不会产生任何效果。可变字体的文件名通常会标明其支持的轴。取值必须在 0.0（未填充）到 1.0（已填充）之间（含边界值）。

可用于传达动画或交互中的状态转换。

默认值取自最近的 [IconTheme] 的 [IconThemeData.fill]。

另请参阅：

- [weight]，用于控制笔画粗细。
- [grade]，用于以更精细的方式控制笔画粗细。
- [opticalSize]，用于控制光学尺寸。

### fontWeight

绘制文本时使用的字重（例如粗体）。

### grade

绘制图标时使用的等级（精细笔画粗细）。

要求底层图标字体支持 `GRAD` [FontVariation] 轴，否则不会产生任何效果。可变字体的文件名通常会标明其支持的轴。可以为负值。

grade 和 [weight] 都会影响符号的笔画粗细，但 grade 对符号尺寸的影响更小。

某些文本字体也支持 grade。可以在文本和符号之间匹配 grade 等级，以获得协调的视觉效果。例如，如果文本字体的 grade 值为 -25，符号也可以匹配一个合适的值，比如 -25。

默认值取自最近的 [IconTheme] 的 [IconThemeData.grade]。

另请参阅：

- [fill]，用于控制填充度。
- [weight]，用于以较不精细的方式控制笔画粗细。
- [opticalSize]，用于控制光学尺寸。
- https://fonts.google.com/knowledge/glossary/grade_axis

### icon

要显示的图标。可用的图标见 [Icons] 中的说明。

该图标可以为 null，此时组件会渲染为指定 [size] 大小的空白区域。

### opticalSize

绘制图标时使用的光学尺寸。

要求底层图标字体支持 `opsz` [FontVariation] 轴，否则不会产生任何效果。可变字体的文件名通常会标明其支持的轴。取值必须大于 0。

要使图标在不同尺寸下看起来一致，笔画粗细必须随图标尺寸的缩放而变化。光学尺寸提供了一种在图标尺寸变化时自动调整笔画粗细的方式。

默认值取自最近的 [IconTheme] 的 [IconThemeData.opticalSize]。

另请参阅：

- [fill]，用于控制填充度。
- [weight]，用于控制笔画粗细。
- [grade]，用于以更精细的方式控制笔画粗细。
- https://fonts.google.com/knowledge/glossary/optical_size_axis

### semanticLabel

图标的语义标签。

会被辅助技术（例如 TalkBack/VoiceOver）播报。该标签不会显示在界面上。

- [SemanticsProperties.label]，在底层 [Semantics] 组件中被设为 [semanticLabel]。

### shadows

一组将被绘制在图标下方的 [Shadow]。

支持多重阴影，以模拟来自多个光源的光照效果。

阴影的顺序必须一致，[Icon] 才会被视为等价，因为顺序会产生不同的透明度效果。

默认值取自最近的 [IconTheme] 的 [IconThemeData.shadows]。

### size

图标的尺寸，单位为逻辑像素。

图标占据一个宽和高都等于 size 的正方形区域。

默认值取自最近的 [IconTheme] 的 [IconThemeData.size]。

如果此 [Icon] 被放置在某个 [IconButton] 内部，应改用 [IconButton.iconSize]，这样 [IconButton] 也能将水波纹区域设为相应的尺寸。[IconButton] 会通过 [IconTheme] 将尺寸向下传递给 [Icon]。

### textDirection

渲染图标时使用的文本方向。

如果为 null，则改用环境中的 [Directionality]。

有些图标会遵循阅读方向。例如，"返回"按钮在从左到右的环境中指向左侧，而在从右到左的环境中指向右侧。这类图标的 [IconData.matchTextDirection] 字段会被设为 true，[Icon] 组件会使用 [textDirection] 来确定绘制图标的方向。

如果 [icon] 的 [IconData.matchTextDirection] 字段为 false，此属性不会产生任何效果，但为了保持一致性，必须始终指定一个文本方向值——无论是直接通过此属性指定，还是通过 [Directionality] 指定。

### weight

绘制图标时使用的笔画粗细。

要求底层图标字体支持 `wght` [FontVariation] 轴，否则不会产生任何效果。可变字体的文件名通常会标明其支持的轴。取值必须大于 0。

默认值取自最近的 [IconTheme] 的 [IconThemeData.weight]。

另请参阅：

- [fill]，用于控制填充度。
- [grade]，用于以更精细的方式控制笔画粗细。
- [opticalSize]，用于控制光学尺寸。
- https://fonts.google.com/knowledge/glossary/weight_axis
