---
title: NavigationDrawer
slug: NavigationDrawer-class
---

Material Design 导航抽屉组件。

除了普通的 [Drawer] 之外，导航抽屉还提供了一种持久且便捷的方式，用于在应用的主要目的地之间切换。

图标和文字的样式不受父级 [DefaultTextStyle] 或 [IconTheme] 影响，而是由参数或 [NavigationDrawerThemeData] 控制。

[children] 是要在抽屉中显示的组件列表。这些可以是任意组件的混合，但 [NavigationDrawerDestination] 会得到特殊处理。它们会被视为一个组，当其中一个被选中时，会以选中目的地在该组中对应的索引调用 [onDestinationSelected]。

<callout-box>

此示例展示了在 [Scaffold] 组件中使用的 [NavigationDrawer]。该 [NavigationDrawer] 包含一个标题组件、一个分隔线组件和三个 [NavigationDrawerDestination] 组件。初始的 [selectedIndex] 为 0。[onDestinationSelected] 回调会更改选中项的索引，并在 [Scaffold] 的主体中显示对应的组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/navigation_drawer/navigation_drawer.0.dart#body}

</callout-box>

另请参阅：

- [Scaffold.drawer]，在此指定一个 [Drawer] 以便显示它。
- [Scaffold.of]，用于获取当前的 [ScaffoldState]，它负责管理抽屉的显示与动画。
- [ScaffoldState.openDrawer]，用于显示其 [Drawer]（如果有的话）。
- <https://material.io/design/components/navigation-drawer.html>

## 构造函数

### new

```dart
const NavigationDrawer({
  super.key,
  required List<Widget> children,
  Widget? header,
  Widget? footer,
  Color? backgroundColor,
  Color? shadowColor,
  Color? surfaceTintColor,
  double? elevation,
  Color? indicatorColor,
  ShapeBorder? indicatorShape,
  ValueChanged<int>? onDestinationSelected,
  int? selectedIndex = 0,
  EdgeInsetsGeometry tilePadding = const EdgeInsets.symmetric(
    horizontal: 12.0,
  ),
})
```

创建一个 Material Design 导航抽屉组件。

## 实例属性

### backgroundColor

承载 [NavigationDrawer] 内容的 [Material] 的背景颜色。

如果为 null，则使用 [NavigationDrawerThemeData.backgroundColor]。如果该值也为 null，则回退到 [ColorScheme.surfaceContainerLow]。

### children

定义导航抽屉中各项的外观。

该列表包含 [NavigationDrawerDestination] 组件和/或自定义组件（如标题和分隔线）。

### elevation

[NavigationDrawer] 自身的高度（elevation）。

如果为 null，则使用 [NavigationDrawerThemeData.elevation]。如果该值也为 null，则为 1.0。

### footer

显示在布局底部的组件。

通常用于操作按钮、导航控件或其他页脚内容。

### header

显示在布局顶部的组件。

通常用于标题、导航栏或其他页眉内容。

### indicatorColor

此目的地被选中时 [indicatorShape] 的颜色。

如果为 null，则使用 [NavigationDrawerThemeData.indicatorColor]。如果该值也为 null，则默认使用 [ColorScheme.secondaryContainer]。

### indicatorShape

选中指示器的形状。

如果为 null，则使用 [NavigationDrawerThemeData.indicatorShape]。如果该值也为 null，则默认使用 [StadiumBorder]。

### onDestinationSelected

当某个 [NavigationDrawerDestination] 子项被选中时调用。

此回调通常会更新传给 [selectedIndex] 的整数值。

更新 [selectedIndex] 后，[NavigationDrawer] 会被重建。

### selectedIndex

当前选中的 [NavigationDrawerDestination] 在目的地列表中的索引，如果没有选中任何目的地则为 null。

有效的 [selectedIndex] 应满足 0 <= [selectedIndex] < [NavigationDrawerDestination] 的数量。对于像 `-1` 这样的无效 [selectedIndex]，所有目的地都会显示为未选中状态。

### shadowColor

用于表示高度的投影颜色。

如果为 null，则使用 [NavigationDrawerThemeData.shadowColor]。如果该值也为 null，则默认值为 [Colors.transparent]，表示不显示投影。

有关投影的更多细节，请参阅 [Material.shadowColor]。

### surfaceTintColor

承载 [NavigationDrawer] 内容的 [Material] 的表面色调（surface tint）。

不建议使用此属性。[Material 3 规范](https://m3.material.io/styles/color/the-color-system/color-roles) 在其 [ColorScheme] 中引入了一套基于色调（tone）的表面和表面容器，提供了更高的灵活性。此举意在最终从框架中移除表面色调颜色。

如果为 null，则使用 [NavigationDrawerThemeData.surfaceTintColor]。如果该值也为 null，则默认值为 [Colors.transparent]。

### tilePadding

定义 [NavigationDrawerDestination] 组件（抽屉条目）的内边距。

默认值为 `EdgeInsets.symmetric(horizontal: 12.0)`。
