---
title: NavigationDestination
slug: NavigationDestination-class
---

一个 Material 3 [NavigationBar] 目的地。

在图标下方显示一个标签。与 [NavigationBar.destinations] 搭配使用。

另请参阅：

- [NavigationBar]，包含一个可交互的代码示例。

## 构造函数

### new

```dart
const NavigationDestination({
  super.key,
  required Widget icon,
  Widget? selectedIcon,
  required String label,
  String? tooltip,
  bool enabled = true,
})
```

创建一个带有图标和标签的导航栏目的地，用于 [NavigationBar.destinations] 中。

## 实例属性

### enabled

表示此目的地是否可被选择。

默认值为 true。

### icon

为此 [NavigationDestination] 显示的 [Widget]（通常是一个 [Icon]）。

该图标会使用 [NavigationBarThemeData.iconTheme]。如果此值为 null，默认的 [IconThemeData] 将使用大小 24.0 和 [ColorScheme.onSurface]。

### label

显示在此 [NavigationDestination] 图标下方的文本标签。

与之配套的 [Text] 组件会使用 [NavigationBarThemeData.labelTextStyle]。如果此值为 null，默认文本样式在目的地被选中时使用带 [ColorScheme.onSurface] 的 [TextTheme.labelMedium]，未选中时使用 [ColorScheme.onSurfaceVariant]。如果 [ThemeData.useMaterial3] 为 false，默认文本样式将使用带 [ColorScheme.onSurface] 的 [TextTheme.labelSmall]。

### selectedIcon

用户长按此目的地时，此 [NavigationDestination] 被选中时显示的可选 [Widget]（通常是一个 [Icon]）。

如果 [selectedIcon] 非 null，则当此目的地从未选中变为已选中时，会从 [icon] 淡入淡出到 [selectedIcon]。

该图标会使用带有 [WidgetState.selected] 的 [NavigationBarThemeData.iconTheme]。如果此值为 null，默认的 [IconThemeData] 将使用大小 24.0 和 [ColorScheme.onSurface]。

### tooltip

用户长按此目的地时，在其提示框中显示的文本。

如果 [tooltip] 是一个空字符串，则不会显示提示框。

默认值为 null，此时会使用 [label] 文本。
