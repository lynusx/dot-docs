---
title: VerticalDivider
slug: VerticalDivider-class
---

一条细细的垂直线，两侧带有内边距。

在 Material Design 语言中，这表示一条分隔线。垂直分隔线可用于水平滚动的列表，例如将 [ListView.scrollDirection] 设为 [Axis.horizontal] 的 [ListView]。

该盒子的总宽度由 [width] 控制，合适的内边距会根据宽度自动计算。

<callout-box>

此示例展示了如何在一个 [Row] 中的紫色和橙色盒子之间显示一条 [VerticalDivider]。该 [VerticalDivider] 宽 20 逻辑像素，包含一条水平居中、粗 1 逻辑像素的黑线。灰线缩进 20 逻辑像素。

{@macro material_ui.dartpad_guide}

{@example /example/lib/divider/vertical_divider.0.dart#body}

</callout-box>

<callout-box>

此示例展示了如何创建 [VerticalDivider] 组件，具体描述见：https://m3.material.io/components/divider/overview

{@macro material_ui.dartpad_guide}

{@example /example/lib/divider/vertical_divider.1.dart#body}

</callout-box>

另请参阅：

- [ListView.separated]，可用于生成垂直分隔线。
- [Divider]，此组件的横向对应版本。
- <https://material.io/design/components/dividers.html>

## 构造函数

### new

```dart
const VerticalDivider({
  super.key,
  double? width,
  double? thickness,
  double? indent,
  double? endIndent,
  Color? color,
  BorderRadiusGeometry? radius,
})
```

创建一个 Material Design 垂直分隔线。

[width]、[thickness]、[indent] 和 [endIndent] 必须为 null 或非负值。

## 实例属性

### color

绘制线条时使用的颜色。

如果为 null，则使用 [DividerThemeData.color]。如果该值也为 null，则使用 [ThemeData.dividerColor]。

<callout-box>

```dart
const Divider(
  color: Colors.deepOrange,
)
```

</callout-box>

### endIndent

分隔线下方的空白量。

如果为 null，则使用 [DividerThemeData.endIndent]。如果该值也为 null，则默认值为 0.0。

### indent

分隔线上方的空白量。

如果为 null，则使用 [DividerThemeData.indent]。如果该值也为 null，则默认值为 0.0。

### radius

分隔线边框的圆角半径。

如果为 null，则使用 [BoxDecoration] 的默认圆角半径。

### thickness

分隔线内绘制线条的粗细。

[thickness] 为 0.0 的分隔线始终绘制为一条宽度恰好为一个设备像素的线。

如果为 null，则使用 [DividerThemeData.thickness]，其默认值为 0.0。

### width

分隔线的宽度。

分隔线本身始终绘制为一条垂直线，并在该值指定的宽度范围内水平居中。

如果为 null，则使用 [DividerThemeData.space]。如果该值也为 null，则默认值为 16.0。
