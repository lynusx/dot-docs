---
title: Divider
slug: Divider-class
---

一条细细的水平线，两侧带有内边距。

在 Material Design 语言中，这表示一条分隔线。分隔线可用于列表、[Drawer] 以及其他需要分隔内容的场景。

要在 [ListTile] 之间创建分隔线，可以考虑使用为此场景优化过的 [ListTile.divideTiles]。

要了解更多信息，请参阅 [Flutter YouTube 频道](https://www.youtube.com/watch?v=_liUC641Nmk)上关于 [Divider] 的介绍。

该盒子的总高度由 [height] 控制，合适的内边距会根据高度自动计算。

<callout-box>

此示例展示了如何在一个 Column 中的橙色和蓝色盒子之间显示一条 Divider。该 Divider 高 20 逻辑像素，包含一条垂直居中、粗 5 逻辑像素的黑线。黑线缩进 20 逻辑像素。

![](https://flutter.github.io/assets-for-api-docs/assets/material/divider.png)

{@macro material_ui.dartpad_guide}

{@example /example/lib/divider/divider.0.dart#body}

</callout-box>

<callout-box>

此示例展示了如何创建 [Divider] 组件，具体描述见：https://m3.material.io/components/divider/overview

{@macro material_ui.dartpad_guide}

{@example /example/lib/divider/divider.1.dart#body}

</callout-box>

另请参阅：

- [PopupMenuDivider]，功能等效但用于弹出菜单。
- [ListTile.divideTiles]，另一种在列表中分隔组件的方式。
- [VerticalDivider]，此组件的纵向对应版本。
- <https://material.io/design/components/dividers.html>

## 构造函数

### new

```dart
const Divider({
  super.key,
  double? height,
  double? thickness,
  double? indent,
  double? endIndent,
  Color? color,
  BorderRadiusGeometry? radius,
})
```

创建一个 Material Design 分隔线。

[height]、[thickness]、[indent] 和 [endIndent] 必须为 null 或非负值。

## 静态方法

### createBorderSide

```dart
BorderSide createBorderSide(
  BuildContext? context, {
  Color? color,
  double? width,
})
```

计算表示分隔线的 [BorderSide]。

如果 [color] 为 null，则使用 [DividerThemeData.color]。如果该值也为 null，那么当 [ThemeData.useMaterial3] 为 true 时，默认使用 [ThemeData.colorScheme] 的 [ColorScheme.outlineVariant]；否则使用 [ThemeData.dividerColor]。

如果 [width] 为 null，则使用 [DividerThemeData.thickness]。如果该值也为 null，则默认值为 0.0（细线边框）。

如果 [context] 为 null，则使用 [BorderSide] 的默认颜色，并使用默认宽度 0.0。

<callout-box>

此示例使用该方法创建一个上下均带分隔线的盒子。这在列表中很有用，例如可以用来将可滚动区域与界面其余部分分隔开。

```dart
DecoratedBox(
  decoration: BoxDecoration(
    border: Border(
      top: Divider.createBorderSide(context),
      bottom: Divider.createBorderSide(context),
    ),
  ),
  // child: ...
)
```

</callout-box>

## 实例属性

### color

{@template material_ui.Divider.color}
绘制线条时使用的颜色。

如果为 null，则使用 [DividerThemeData.color]。如果该值也为 null，则使用 [ThemeData.dividerColor]。
{@endtemplate}

<callout-box>

```dart
const Divider(
  color: Colors.deepOrange,
)
```

</callout-box>

### endIndent

分隔线尾部边缘的空白量。

{@template material_ui.Divider.endIndent}
如果为 null，则使用 [DividerThemeData.endIndent]。如果该值也为 null，则默认值为 0.0。
{@endtemplate}

### height

分隔线的高度范围。

分隔线本身始终绘制为一条水平线，并在该值指定的高度范围内垂直居中。

如果为 null，则使用 [DividerThemeData.space]。如果该值也为 null，则默认值为 16.0。

### indent

分隔线前部边缘的空白量。

{@template material_ui.Divider.indent}
如果为 null，则使用 [DividerThemeData.indent]。如果该值也为 null，则默认值为 0.0。
{@endtemplate}

### radius

{@template material_ui.Divider.radius}
分隔线边框的圆角半径。

如果为 null，则使用 [DividerThemeData.radius]。如果该值也为 null，则使用 [BoxDecoration] 的默认圆角半径。
{@endtemplate}

### thickness

分隔线内绘制线条的粗细。

{@template material_ui.Divider.thickness}
[thickness] 为 0.0 的分隔线始终绘制为一条高度恰好为一个设备像素的线。

如果为 null，则使用 [DividerThemeData.thickness]。如果该值也为 null，则默认值为 0.0。
{@endtemplate}
