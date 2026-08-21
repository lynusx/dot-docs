---
title: NavigationDrawerDestination
slug: NavigationDrawerDestination-class
---

一个 Material Design 的 [NavigationDrawer] 目的地。

显示一个带标签的图标，用于 [NavigationDrawer.children]。

## 构造函数

### new

```dart
const NavigationDrawerDestination({
  super.key,
  Color? backgroundColor,
  required Widget icon,
  Widget? selectedIcon,
  required Widget label,
  bool enabled = true,
})
```

创建一个导航抽屉目的地。

## 实例属性

### backgroundColor

此目的地的背景颜色。

如果为 null，则不设置背景，[NavigationDrawer.backgroundColor] 会显现出来。

这是此抽屉目的地背后整个矩形区域的背景颜色。如果只想自定义指示器颜色，可考虑使用 [NavigationDrawer.indicatorColor]。

### enabled

表示此目的地是否可选中。

默认值为 true。

### icon

为此 [NavigationDestination] 显示的 [Widget]（通常是一个 [Icon]）。

此图标会使用 [NavigationDrawerThemeData.iconTheme]。如果为 null，默认的 [IconThemeData] 会使用 24.0 的尺寸和 [ColorScheme.onSurfaceVariant]。

### label

出现在图标右侧的文本标签。

配套的 [Text] 组件会使用 [NavigationDrawerThemeData.labelTextStyle]。如果为 null，默认的文本样式会使用 [TextTheme.labelLarge] 搭配 [ColorScheme.onSurfaceVariant]。

### selectedIcon

此 [NavigationDestination] 被选中时显示的可选 [Widget]（通常是一个 [Icon]）。

如果 [selectedIcon] 非空，则此目的地从未选中变为选中时，会从 [icon] 渐变为 [selectedIcon]。

此图标会使用带有 [WidgetState.selected] 的 [NavigationDrawerThemeData.iconTheme]。如果为 null，默认的 [IconThemeData] 会使用 24.0 的尺寸和 [ColorScheme.onSecondaryContainer]。
