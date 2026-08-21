---
title: ExpansionPanelList
slug: ExpansionPanelList-class
---

一个 Material 可展开面板列表，负责布局其子组件并为展开过程添加动画。

展开状态发生变化时会调用 [expansionCallback]。对于普通的 [ExpansionPanelList] 组件，由父组件负责使用更新后的 [ExpansionPanel.isExpanded] 值重建 [ExpansionPanelList]。对于 [ExpansionPanelList.radio] 组件，展开状态在内部进行跟踪，回调会针对正在关闭的先前打开面板和正在打开的先前关闭面板分别调用。

<callout-box>

以下是使用 [ExpansionPanelList] 的一个简单示例。

{@macro material_ui.dartpad_guide}

{@example /example/lib/expansion_panel/expansion_panel_list.0.dart#body}

</callout-box>

另请参阅：

- [ExpansionPanel]，用于 [children] 属性中。
- [ExpansionPanelList.radio]，此组件的一个变体，任意时刻只能有一个面板处于打开状态。
- <https://material.io/design/components/lists.html#types>

## 构造函数

### new

```dart
const ExpansionPanelList({
  super.key,
  List<ExpansionPanel> children = const <ExpansionPanel>[],
  ExpansionPanelCallback? expansionCallback,
  Duration animationDuration = kThemeAnimationDuration,
  EdgeInsets expandedHeaderPadding = _kPanelHeaderExpandedDefaultPadding,
  Color? dividerColor,
  double elevation = 2,
  Color? expandIconColor,
  double materialGapSize = 16.0,
})
```

创建一个可展开面板列表组件。按下某个可展开面板的展开/折叠按钮时会触发 [expansionCallback]。

### radio

```dart
const ExpansionPanelList.radio({
  super.key,
  List<ExpansionPanel> children = const <ExpansionPanelRadio>[],
  ExpansionPanelCallback? expansionCallback,
  Duration animationDuration = kThemeAnimationDuration,
  Object? initialOpenPanelValue,
  EdgeInsets expandedHeaderPadding = _kPanelHeaderExpandedDefaultPadding,
  Color? dividerColor,
  double elevation = 2,
  Color? expandIconColor,
  double materialGapSize = 16.0,
})
```

创建一个单选式可展开面板列表组件。

此组件最多允许列表中的一个面板处于打开状态。按下某个可展开面板的展开/折叠按钮时会触发该回调。[children] 对象必须是 [ExpansionPanelRadio] 的实例。

<callout-box>

以下是实现 ExpansionPanelList.radio 的一个简单示例。

{@macro material_ui.dartpad_guide}

{@example /example/lib/expansion_panel/expansion_panel_list.expansion_panel_list_radio.0.dart#body}

</callout-box>

## 实例属性

### animationDuration

展开动画的持续时间。

### children

可展开面板列表的子组件。它们的布局方式与 [ListBody] 类似。

### dividerColor

定义 [ExpansionPanel.isExpanded] 为 false 时分隔线的颜色。

如果 [dividerColor] 为 null，则使用 [DividerThemeData.color]。如果该值也为 null，则使用 [ThemeData.dividerColor]。

### elevation

定义 [ExpansionPanel] 展开时的高度。

默认高度值为 2。

### expandIconColor

{@macro material_ui.ExpandIcon.color}

### expandedHeaderPadding

面板标题展开时周围的内边距。

默认情况下，展开时会在标题的垂直方向（上方和下方）各添加 16px 的间距。

### expansionCallback

每当按下某个展开/折叠按钮时调用的回调。传给该回调的参数为被按下面板的索引，以及该面板当前是否处于展开状态。

如果使用 [ExpansionPanelList.radio]，若之前有另一个面板处于打开状态，该回调可能会被调用第二次。第二次调用传入的参数是将要关闭的面板的索引，以及 false，表示该面板即将关闭。

对于 [ExpansionPanelList]，该回调在收到面板关闭/打开的通知时应调用 [State.setState]。而 [ExpansionPanelList.radio] 的回调则用于通知父组件发生的变化，因为单选面板的打开/关闭状态是在内部管理的。

此回调可用于在父组件中跟踪面板的展开/折叠状态，以便父组件在需要时对这些变化做出响应。

### initialOpenPanelValue

初始时处于打开状态的面板的值。（此值仅在使用 [ExpansionPanelList.radio] 构造函数初始化时使用。）

### materialGapSize

定义 [ExpansionPanelList.children] 展开时，各子组件之间放置的 [MaterialGap] 的 [MaterialGap.size]。

默认值为 `16.0`。
