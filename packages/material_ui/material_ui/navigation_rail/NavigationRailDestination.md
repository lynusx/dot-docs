---
title: NavigationRailDestination
slug: NavigationRailDestination-class
---

定义一个 [NavigationRail] 按钮，代表一个"目的地"视图。

另请参阅：

- [NavigationRail]

## 构造函数

### new

```dart
const NavigationRailDestination({
  required Widget icon,
  Widget? selectedIcon,
  Color? indicatorColor,
  ShapeBorder? indicatorShape,
  required Widget label,
  EdgeInsetsGeometry? padding,
  bool disabled = false,
})
```

创建一个与 [NavigationRail.destinations] 搭配使用的 destination。

当 [NavigationRail.labelType] 为 [NavigationRailLabelType.none] 时，标签仍会用于语义化，如果 [NavigationRail.extended] 为 true，标签也可能仍会显示。

## 实例属性

### disabled

表示此 destination 不可访问。

### icon

该 destination 的图标。

图标通常是 [Icon] 或 [ImageIcon] 组件。如果提供的是其他类型的组件，则应自行配置以匹配当前 [IconTheme] 的尺寸和颜色。

如果提供了 [selectedIcon]，则此图标只会在 destination 未被选中时显示。

为了让 [NavigationRail] 更易于访问，建议选择同时具有描边版和填充版的图标，例如 [Icons.cloud] 和 [Icons.cloud_queue]。应将 [icon] 设置为描边版，[selectedIcon] 设置为填充版。

### indicatorColor

此 destination 被选中时 [indicatorShape] 的颜色。

### indicatorShape

选中指示器的形状。

### label

该 destination 的标签。

与 [NavigationRail] 搭配使用时必须提供标签。当 [NavigationRail.labelType] 为 [NavigationRailLabelType.none] 时，标签仍会用于语义化，如果 [NavigationRail.extended] 为 true，标签也可能仍会显示。

### padding

该 destination 条目的内缩边距。

### selectedIcon

此 destination 被选中时显示的替代图标。

如果未提供此图标，[NavigationRail] 在两种状态下都会显示 [icon]，但仍会应用 [NavigationRail.selectedIconTheme] 的尺寸、颜色和不透明度。

另请参阅：

- [NavigationRailDestination.icon]，了解如何搭配图标。
