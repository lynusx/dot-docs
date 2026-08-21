---
title: Badge
slug: Badge-class
---

Material Design "徽标"（badge）。

徽标的 [label] 用于传达关于其 [child] 的少量信息，比如计数或状态。如果 label 为 null，这就是一个"小号"徽标，显示为直径为 [smallSize] 的填充圆形。否则，这就是一个高度为 [largeSize] 的 [StadiumBorder] 形状"大号"徽标。

徽标通常用于装饰 [BottomNavigationBarItem]、[NavigationRailDestination] 中的图标，或按钮的图标（如 [TextButton.icon]）。徽标的默认配置适合与默认大小（24）的 [Icon] 搭配使用。

<callout-box>

此示例展示了如何创建一个带有 label 和计数、包裹在 [IconButton] 图标上的 [Badge]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/badge/badge.0.dart#body}

</callout-box>

## 构造函数

### new

```dart
const Badge({
  super.key,
  Color? backgroundColor,
  Color? textColor,
  double? smallSize,
  double? largeSize,
  TextStyle? textStyle,
  EdgeInsetsGeometry? padding,
  AlignmentGeometry? alignment,
  Offset? offset,
  Widget? label,
  bool isLabelVisible = true,
  Widget? child,
})
```

创建一个将 [label] 叠放在 [child] 之上的 Badge。

如果 [label] 为 null，则只显示一个填充圆形。否则，[label] 会显示在一个 [StadiumBorder] 形状的区域内。

### count

```dart
Badge.count({
  super.key,
  Color? backgroundColor,
  Color? textColor,
  double? smallSize,
  double? largeSize,
  TextStyle? textStyle,
  EdgeInsetsGeometry? padding,
  AlignmentGeometry? alignment,
  Offset? offset,
  required int count,
  int maxCount = 999,
  bool isLabelVisible = true,
  Widget? child,
})
```

创建带有基于 [count] 数字标签的徽标的便捷构造函数。

用一个显示以下内容的 [Text] 组件初始化 [label]：

- 如果 [count] 的值小于或等于 [maxCount]，显示该值；
- 否则显示"[maxCount]+"。

例如，如果 [count] 为 1000，[maxCount] 为 99，则标签将显示"99+"。

## 实例属性

### alignment

与 [offset] 结合使用，用于确定 [label] 相对于 [child] 的位置。

alignment 用与 [Align] 组件子组件相同的方式来定位 label，不同的是，alignment 是按照 label 为一个 [largeSize] 大小的正方形来解析的，随后再加上 [offset]。

此值仅在 [label] 不为 null 时使用。

默认为 [BadgeTheme] 的 alignment，如果主题值为 null，则默认为 [AlignmentDirectional.topEnd]。

### backgroundColor

徽标的填充颜色。

默认为 [BadgeTheme] 的背景色，如果主题值为 null，则默认为 [ColorScheme.error]。

### child

徽标叠放于其上的组件。

通常是属于 [BottomNavigationBarItem] 或 [NavigationRailDestination] 的默认大小 [Icon]。

### isLabelVisible

如果为 false，则不包含徽标的 [label]。

此标志默认为 true。它便于创建只在特定条件下才显示的徽标。

### label

徽标的内容，通常是一个包含 1 到 4 个字符的 [Text] 组件。

如果 label 为 null，这就是一个"小号"徽标，显示为直径为 [smallSize] 的填充圆形。否则，这就是一个高度为 [largeSize] 的 [StadiumBorder] 形状"大号"徽标。

### largeSize

当 [label] 不为 null 时，徽标的高度。

默认为 [BadgeTheme] 的 large size，如果主题值为 null，则默认为 16。如果重写了默认值，最好同时也重写 [padding] 和 [alignment]。

### offset

与 [alignment] 结合使用，用于确定 [label] 相对于 [child] 的位置。

此值仅在 [label] 不为 null 时使用。

默认为 [BadgeTheme] 的 offset；如果主题值为 null，则对于 [TextDirection.ltr] 默认为 `Offset(4, -4)`，对于 [TextDirection.rtl] 默认为 `Offset(-4, -4)`。

### padding

添加到徽标 label 上的内边距。

此值仅在 [label] 不为 null 时使用。

默认为 [BadgeTheme] 的 padding；如果主题值为 null，则默认为左右各 4 像素。

### smallSize

当 [label] 为 null 时，徽标的直径。

默认为 [BadgeTheme] 的 small size，如果主题值为 null，则默认为 6。

### textColor

徽标 [label] 文字的颜色。

此颜色会覆盖 label 的 [textStyle] 颜色。

默认为 [BadgeTheme] 的前景色，如果主题值为 null，则默认为 [ColorScheme.onError]。

### textStyle

徽标 label 使用的 [DefaultTextStyle]。

该文本样式的颜色会被 [textColor] 覆盖。

此值仅在 [label] 不为 null 时使用。

默认为 [BadgeTheme] 的文本样式，如果 badge 主题的值为 null，则默认为整体主题的 [TextTheme.labelSmall]。如果重写了默认文本样式，最好同时也重写 [largeSize]、[padding] 和 [alignment]。
</content>
