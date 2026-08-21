---
title: ExpansionPanel
slug: ExpansionPanel-class
---

一个 Material 可展开面板。它由一个标题和一个主体组成，可以处于展开或折叠状态。面板的主体仅在展开时可见。

在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=2aJZzRMziJc) 上了解更多有关 [ExpansionPanel] 的信息。

可展开面板仅用于作为 [ExpansionPanelList] 的子组件。

有关示例实现，参见 [ExpansionPanelList]。

另请参阅：

- [ExpansionPanelList]
- <https://material.io/design/components/lists.html#types>

## 构造函数

### new

```dart
ExpansionPanel({
  required ExpansionPanelHeaderBuilder headerBuilder,
  required Widget body,
  bool isExpanded = false,
  bool canTapOnHeader = false,
  Color? backgroundColor,
  Color? splashColor,
  Color? highlightColor,
})
```

创建一个可展开面板，用作 [ExpansionPanelList] 的子组件。有关如何使用此组件的示例，参见 [ExpansionPanelList]。

## 实例属性

### backgroundColor

定义面板的背景颜色。

默认值为 [ThemeData.cardColor]。

### body

显示在标题下方的可展开面板主体。

此组件仅在面板展开时可见。

### canTapOnHeader

点击面板标题是否会展开/折叠面板。

默认值为 false。

### headerBuilder

用于构建可展开面板标题的组件构建器。

### highlightColor

如果 [canTapOnHeader] 为 true，定义面板的高亮颜色；如果 [canTapOnHeader] 为 false，则定义展开/折叠 IconButton 的高亮颜色。

如果此值为 null，图标按钮将使用其默认高亮颜色 [ThemeData.highlightColor]；面板（如果 [canTapOnHeader] 为 true）也会使用其默认高亮颜色 [ThemeData.highlightColor]。

### isExpanded

此面板是否处于展开状态。

默认值为 false。

### splashColor

如果 [canTapOnHeader] 为 true，定义面板的水波纹颜色；如果 [canTapOnHeader] 为 false，则定义展开/折叠 IconButton 的水波纹颜色。

如果 [canTapOnHeader] 为 false，且 [ThemeData.useMaterial3] 为 true，此字段将被忽略，因为 [IconButton.splashColor] 会被忽略，此时应改用 [highlightColor]。

如果此值为 null，图标按钮将使用其默认水波纹颜色 [ThemeData.splashColor]；面板（如果 [canTapOnHeader] 为 true）也会使用其默认水波纹颜色 [ThemeData.splashColor]。
