---
title: AnimatedIcon
slug: AnimatedIcon-class
---

在给定的动画进度 [progress] 处显示一个动画图标。

可用的图标在 [AnimatedIcons] 中指定。

在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=pJcbh8pbvJs)上了解更多关于 [AnimatedIcon] 的信息。

<callout-box>

此示例展示了如何创建一个动画图标。该图标会在循环中正向和反向播放动画。

{@macro material_ui.dartpad_guide}

{@example /example/lib/animated_icon/animated_icon.0.dart#body}

</callout-box>

另请参阅：

- [Icons]，包含可用的静态 Material 图标列表。

## 构造函数

### new

```dart
const AnimatedIcon({
  super.key,
  required AnimatedIconData icon,
  required Animation<double> progress,
  Color? color,
  double? size,
  String? semanticLabel,
  TextDirection? textDirection,
})
```

创建一个 AnimatedIcon。

[size] 和 [color] 默认使用当前 [IconTheme] 给定的值。

## 实例属性

### color

绘制图标时使用的颜色。

默认使用当前 [IconTheme] 的颜色（如果有的话）。

如果当前 [IconTheme] 存在，给定的颜色会按其不透明度进行调整。

在 Material 应用中，如果存在一个未指定任何 [IconTheme] 的 [Theme]，那么图标颜色在深色主题下默认为白色，在浅色主题下默认为黑色。

如果既没有指定 [IconTheme] 也没有指定 [Theme]，图标将默认为黑色。

参阅 [Theme] 以设置当前主题，参阅 [ThemeData.brightness] 以设置当前主题的亮度。

### icon

要显示的图标。可用的图标列在 [AnimatedIcons] 中。

### progress

动画图标的动画进度。

该值会被限制在 0 到 1 之间。

它决定了实际显示的帧。

### semanticLabel

图标的语义标签。

会被辅助技术（例如 TalkBack/VoiceOver）读出。此标签不会在界面上显示。

另请参阅：

- [SemanticsProperties.label]，在底层的 [Semantics] 组件中会被设置为 [semanticLabel]。

### size

图标的大小，单位为逻辑像素。

图标占据一个宽高均等于 size 的正方形区域。

默认使用当前 [IconTheme] 的大小。

### textDirection

用于渲染图标的文本方向。

如果为 null，则改用环境中的 [Directionality]。

如果文本方向为 [TextDirection.rtl]，图标将被水平镜像（例如返回箭头会指向右侧）。
</content>
