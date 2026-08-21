---
title: NavigationBar
slug: NavigationBar-class
---

Material 3 导航栏（Navigation Bar）组件。

在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=DVGYddFaLv0) 上了解更多有关 [NavigationBar] 的信息。

导航栏提供了一种持久且便捷的方式，用于在应用的主要目的地之间切换。

此组件不会根据 [ThemeData.visualDensity] 调整自身尺寸。

[MediaQueryData.textScaler] 不会调整此组件本身的尺寸，而是调整长按目的地时显示的 [Tooltip] 的尺寸。

图标和文本的样式不受父级 [DefaultTextStyle] 或 [IconTheme] 的影响，而是由参数或 [NavigationBarThemeData] 控制。

此组件持有一组目的地（通常是 [NavigationDestination]）。

<callout-box>

此示例展示了 [NavigationBar] 在 [Scaffold] 组件中的用法。该 [NavigationBar] 有三个 [NavigationDestination] 组件，初始 [selectedIndex] 设置为索引 0。[onDestinationSelected] 回调会更改选中项的索引，并在 [Scaffold] 的主体中显示对应的组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/navigation_bar/navigation_bar.0.dart#body}

</callout-box>

<callout-box>

此示例展示了 [NavigationBar] 的标签行为。点击某个标签行为选项时，[NavigationBar] 的 [labelBehavior] 会随之更新。

{@macro material_ui.dartpad_guide}

{@example /example/lib/navigation_bar/navigation_bar.1.dart#body}

</callout-box>

<callout-box>

此示例展示了在主 [Scaffold] 组件中使用 [NavigationBar] 来控制目的地页面的可见性。每个目的地都有自己的脚手架和一个提供本地导航的嵌套导航器。该示例中的 [NavigationBar] 有四个具有不同配色方案的 [NavigationDestination] 组件。其 [onDestinationSelected] 回调会更改选中目的地的索引，并在主脚手架的主体内显示对应的页面，该页面拥有各自的本地导航器和脚手架。各目的地页面组织在一个 [Stack] 中，切换目的地时，当前页面会淡出，新页面会淡入。不可见或未在执行动画的目的地会保持为 [Offstage]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/navigation_bar/navigation_bar.2.dart#body}

</callout-box>

另请参阅：

- [NavigationDestination]
- [BottomNavigationBar]
- <https://api.flutter.dev/flutter/material/NavigationDestination-class.html>
- <https://m3.material.io/components/navigation-bar>

## 构造函数

### new

```dart
NavigationBar({
  super.key,
  Duration? animationDuration,
  int selectedIndex = 0,
  required List<Widget> destinations,
  ValueChanged<int>? onDestinationSelected,
  Color? backgroundColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  Color? indicatorColor,
  ShapeBorder? indicatorShape,
  double? height,
  NavigationDestinationLabelBehavior? labelBehavior,
  WidgetStateProperty<Color?>? overlayColor,
  WidgetStateProperty<TextStyle?>? labelTextStyle,
  EdgeInsetsGeometry? labelPadding,
  bool maintainBottomViewPadding = false,
})
```

创建一个 Material 3 导航栏组件。

[destinations] 的值必须是包含两个或更多 [NavigationDestination] 值的列表。

## 实例属性

### animationDuration

决定每个目的地在选中与未选中状态之间切换时的过渡时间。

### backgroundColor

[NavigationBar] 自身的颜色。

如果为 null，则使用 [NavigationBarThemeData.backgroundColor]。如果该值也为 null，则当 [ThemeData.useMaterial3] 为 true 时，取值为 [ColorScheme.surfaceContainer]；为 false 时，默认使用 [ElevationOverlay] 混合 [ColorScheme.surface] 和 [ColorScheme.onSurface] 得到的颜色。

### destinations

此 [NavigationBar] 中的目的地列表（通常是 [NavigationDestination]）。

当 [selectedIndex] 更新时，此列表中位于 [selectedIndex] 处的目的地会从 0（未选中）动画过渡到 1.0（已选中）。当动画处于递增或已完成状态时，该目的地被视为已选中；当动画处于递减或已重置状态时，该目的地被视为未选中。

### elevation

[NavigationBar] 自身的高度。

如果为 null，则使用 [NavigationBarThemeData.elevation]。如果该值也为 null，则当 [ThemeData.useMaterial3] 为 true 时为 3.0，否则为 0.0。

### height

[NavigationBar] 自身的高度。

如果在 [Scaffold.bottomNavigationBar] 中使用，且脚手架为全屏，则安全区域内边距也会自动加到高度上。

此高度不会随 [ThemeData.visualDensity] 或 [MediaQueryData.textScaler] 调整，因为在更大或更小的尺寸下，此组件会因标签被截断或点击目标变小而失去可用性。

如果为 null，则使用 [NavigationBarThemeData.height]。如果该值也为 null，默认值为 80。

### indicatorColor

此目的地被选中时，[indicatorShape] 的颜色。

如果为 null，则使用 [NavigationBarThemeData.indicatorColor]。如果该值也为 null，且 [ThemeData.useMaterial3] 为 true，则使用 [ColorScheme.secondaryContainer]。否则使用不透明度为 0.24 的 [ColorScheme.secondary]。

### indicatorShape

选中指示器的形状。

如果为 null，则使用 [NavigationBarThemeData.indicatorShape]。如果该值也为 null，且 [ThemeData.useMaterial3] 为 true，则使用 [StadiumBorder]。否则使用圆角半径为 16 的 [RoundedRectangleBorder]。

### labelBehavior

定义 [destinations] 的标签如何布局，以及何时显示。

可用于显示所有标签、仅显示选中项的标签，或隐藏所有标签。

如果为 null，则使用 [NavigationBarThemeData.labelBehavior]。如果该值也为 null，默认值为 [NavigationDestinationLabelBehavior.alwaysShow]。

### labelPadding

[NavigationDestination.label] 组件周围的内边距。

如果 [labelPadding] 为 null，则使用 [NavigationBarThemeData.labelPadding]。如果该值也为 null，默认内边距为顶部 4 像素。

### labelTextStyle

标签的文本样式。

如果为 null，则使用 [NavigationBarThemeData.labelTextStyle]。如果该值也为 null，默认文本样式为：目的地被选中时使用带 [ColorScheme.onSurface] 的 [TextTheme.labelMedium]；未选中时使用 [ColorScheme.onSurfaceVariant]；被禁用时使用不透明度为 0.38 的 [ColorScheme.onSurfaceVariant]。

如果 [ThemeData.useMaterial3] 为 false，则默认文本样式为带 [ColorScheme.onSurface] 的 [TextTheme.labelSmall]。

### maintainBottomViewPadding

指定底层 [SafeArea] 是应维持底部的 [MediaQueryData.viewPadding]，而不是底部的 [MediaQueryData.padding]。

当此值为 true 时，可以防止 [NavigationBar] 因内边距值变化而在软键盘打开时发生偏移，尤其是当应用使用 [SystemUiMode.edgeToEdge]（将系统栏渲染在应用之上而不是之外）时。

默认值为 false。

另请参阅：

- [SafeArea.maintainBottomViewPadding]，指定 [SafeArea] 是否应维持底部的 [MediaQueryData.viewPadding]。
- [SystemUiMode.edgeToEdge]，设置一个将状态栏和导航元素渲染在应用之上的全屏显示模式。

### onDestinationSelected

某个 [destinations] 被选中时调用。

此回调通常会更新传给 [selectedIndex] 的整数。

更新 [selectedIndex] 后，[NavigationBar] 将会重建。

### overlayColor

通常用于表示 [NavigationDestination] 获得焦点、被悬停或被按下的高亮颜色。

### selectedIndex

决定当前选中的是 [destinations] 中的哪一个。

更新此值后，[destinations] 中位于 [selectedIndex] 处的目的地会从未选中变为已选中。

### shadowColor

用于表示高度的投影所使用的颜色。

如果为 null，则使用 [NavigationBarThemeData.shadowColor]。如果该值也为 null，默认值为 [Colors.transparent]，表示不显示投影。

有关投影的更多详情，参见 [Material.shadowColor]。

### surfaceTintColor

作为 [backgroundColor] 之上的叠加层、用于表示高度的颜色。

不建议使用此属性。[Material 3 规范](https://m3.material.io/styles/color/the-color-system/color-roles) 在其 [ColorScheme] 中引入了一套基于色调的表面（surface）和表面容器（surface container），提供了更高的灵活性。框架的意图是最终从中移除表面色调叠加颜色。

如果为 null，则使用 [NavigationBarThemeData.surfaceTintColor]。如果该值也为 null，默认值为 [Colors.transparent]。

有关此叠加层如何应用的更多详情，参见 [Material.surfaceTintColor]。
