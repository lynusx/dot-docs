---
title: BottomNavigationBar
slug: BottomNavigationBar-class
---

一个 Material 组件，显示在应用底部，用于在少量视图（通常为 3 到 5 个）之间进行选择。

此组件有一个更新的版本 [NavigationBar]，对于新应用以及配置为 Material 3 的应用（参见 [ThemeData.useMaterial3]），推荐优先使用该版本。

底部导航栏由多个条目组成，条目形式可以是文本标签、图标，或两者兼有，排布在一块 Material 之上。它为应用的顶层视图之间提供快速导航。对于较大的屏幕，侧边导航可能是更好的选择。

底部导航栏通常与 [Scaffold] 搭配使用，作为 [Scaffold.bottomNavigationBar] 参数传入。

底部导航栏的 [type] 决定了其 [items] 的显示方式。如果未指定，当条目数少于 4 个时会自动设置为 [BottomNavigationBarType.fixed]，否则设置为 [BottomNavigationBarType.shifting]。

[items] 的长度必须至少为 2，且每个条目的图标和标签都不能为空。

- [BottomNavigationBarType.fixed]，即条目数少于 4 个时的默认值。如果 [selectedItemColor] 非空，则选中的条目会以该颜色渲染；否则在 [Brightness.light] 主题下使用主题的 [ColorScheme.primary] 颜色，在 [Brightness.dark] 主题下使用 [ColorScheme.secondary] 颜色。如果 [backgroundColor] 为空，导航栏的背景色默认使用 [Material] 的背景色 [ThemeData.canvasColor]（本质上是不透明的白色）。
- [BottomNavigationBarType.shifting]，即条目数为 4 个或更多时的默认值。如果 [selectedItemColor] 为空，所有条目都以白色渲染。导航栏的背景色与选中条目的 [BottomNavigationBarItem.backgroundColor] 相同。这种情况下，假定每个条目都有不同的背景色，并且该背景色能与白色形成良好的对比。

## 迁移到 [NavigationBar]

[NavigationBar] 组件的视觉效果略有不同，详见 Material 3 规范：<https://m3.material.io/components/navigation-bar/overview>。

[NavigationBar] 组件的 API 也略有差异。要从 [BottomNavigationBar] 迁移到 [NavigationBar]，需要进行以下改动。

1. 不再使用接收 [BottomNavigationBarItem] 列表的 [BottomNavigationBar.items]，而是使用接收组件列表的 [NavigationBar.destinations]。通常会使用 [NavigationDestination] 组件列表。与 [BottomNavigationBarItem] 一样，[NavigationDestination] 也有 label 和 icon 字段。

2. 不再使用 [BottomNavigationBar.onTap]，而是使用 [NavigationBar.onDestinationSelected]，它同样是一个在用户点击导航栏条目时调用的回调。

3. 不再使用 [BottomNavigationBar.currentIndex]，而是使用 [NavigationBar.selectedIndex]，它同样是一个表示选中目标索引的整数。

4. 你可能还需要调整 [NavigationBar] 的样式，详情请参阅 [NavigationBar] 构造函数中的相关属性。

## 使用 [BottomNavigationBar]

<callout-box>

此示例展示了在 [Scaffold] 组件中使用 [BottomNavigationBar] 的方式。该 [BottomNavigationBar] 包含 3 个 [BottomNavigationBarItem] 组件，因此默认使用 [BottomNavigationBarType.fixed]，且 [currentIndex] 设置为索引 0。选中项为琥珀色。`_onItemTapped` 函数会更改选中项的索引，并在 [Scaffold] 中央显示相应的消息。

{@macro material_ui.dartpad_guide}

{@example /example/lib/bottom_navigation_bar/bottom_navigation_bar.0.dart#body}

</callout-box>

<callout-box>

此示例展示了如何将上述 [BottomNavigationBar] 迁移到新的 [NavigationBar]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/navigation_bar/navigation_bar.0.dart#body}

</callout-box>

<callout-box>

此示例展示了在 [Scaffold] 组件中使用 [BottomNavigationBar] 的方式。该 [BottomNavigationBar] 包含 4 个 [BottomNavigationBarItem] 组件，因此默认使用 [BottomNavigationBarType.shifting]，且 [currentIndex] 设置为索引 0。选中项为琥珀色。每个 [BottomNavigationBarItem] 组件还定义了 backgroundColor 属性，该属性会在对应条目被选中时改变 [BottomNavigationBar] 的背景色。`_onItemTapped` 函数会更改选中项的索引，并在 [Scaffold] 中央显示相应的消息。

{@macro material_ui.dartpad_guide}

{@example /example/lib/bottom_navigation_bar/bottom_navigation_bar.1.dart#body}

</callout-box>

<callout-box>

此示例展示了在 [Scaffold] 组件中使用具有不同交互模式的 [BottomNavigationBar]。连续点击第一个 [BottomNavigationBarItem] 两次会使用 [ScrollController] 将 [ListView] 动画滚动到顶部。第二个 [BottomNavigationBarItem] 会显示一个模态对话框。

{@macro material_ui.dartpad_guide}

{@example /example/lib/bottom_navigation_bar/bottom_navigation_bar.2.dart#body}

</callout-box>

另请参阅：

- [BottomNavigationBarItem]
- [Scaffold]
- <https://material.io/design/components/bottom-navigation.html>
- [NavigationBar]，此组件在 Material Design 3 中的替代方案。

## 构造函数

### new

```dart
BottomNavigationBar({
  super.key,
  required List<BottomNavigationBarItem> items,
  ValueChanged<int>? onTap,
  int currentIndex = 0,
  double? elevation,
  BottomNavigationBarType? type,
  Color? fixedColor,
  Color? backgroundColor,
  double iconSize = 24.0,
  Color? selectedItemColor,
  Color? unselectedItemColor,
  IconThemeData? selectedIconTheme,
  IconThemeData? unselectedIconTheme,
  double selectedFontSize = 14.0,
  double unselectedFontSize = 12.0,
  TextStyle? selectedLabelStyle,
  TextStyle? unselectedLabelStyle,
  bool? showSelectedLabels,
  bool? showUnselectedLabels,
  MouseCursor? mouseCursor,
  bool? enableFeedback,
  BottomNavigationBarLandscapeLayout? landscapeLayout,
  bool useLegacyColorScheme = true,
})
```

创建一个底部导航栏，通常用作 [Scaffold] 的 [Scaffold.bottomNavigationBar] 参数。

[items] 的长度必须至少为 2，且每个条目的图标和标签都不能为空。

如果 [type] 为空，则当 [items] 为 2 或 3 个时使用 [BottomNavigationBarType.fixed]，否则使用 [BottomNavigationBarType.shifting]。

[iconSize]、[selectedFontSize]、[unselectedFontSize] 和 [elevation] 参数必须为非负数。

如果 [selectedLabelStyle] 和 [unselectedLabelStyle] 的 color 值非空，将优先使用它们，而不是 [selectedItemColor] 和 [unselectedItemColor]。

如果使用自定义的 [IconThemeData]，必须同时提供 [selectedIconTheme] 和 [unselectedIconTheme]，且必须设置 [IconThemeData.color] 和 [IconThemeData.size]。

如果 [useLegacyColorScheme] 设置为 `false`，选中图标将使用 [selectedIconTheme] 的值，而不是 [iconSize] 和 [selectedItemColor]。未选中图标将使用 [unselectedIconTheme] 的值，而不是 [iconSize] 和 [unselectedItemColor]。

如果同时设置了 [selectedLabelStyle].fontSize 和 [selectedFontSize]，将使用 [selectedLabelStyle].fontSize。

[selectedItemColor] 和 [fixedColor] 只能指定其中一个。优先使用前者，[fixedColor] 仅为向后兼容而保留。

如果 [showSelectedLabels] 为 `null`，则使用 [BottomNavigationBarThemeData.showSelectedLabels]。如果 [BottomNavigationBarThemeData.showSelectedLabels] 也为空，则 [showSelectedLabels] 默认为 `true`。

如果 [showUnselectedLabels] 为 `null`，则使用 [BottomNavigationBarThemeData.showUnselectedLabels]。如果 [BottomNavigationBarThemeData.showSelectedLabels] 也为空，则当 [type] 为 [BottomNavigationBarType.fixed] 时 [showUnselectedLabels] 默认为 `true`，为 [BottomNavigationBarType.shifting] 时默认为 `false`。

## 实例属性

### backgroundColor

[BottomNavigationBar] 本身的颜色。

如果 [type] 为 [BottomNavigationBarType.shifting] 且 [items] 设置了 [BottomNavigationBarItem.backgroundColor]，条目的 backgroundColor 会以水波纹形式覆盖此颜色。

### currentIndex

当前激活的 [BottomNavigationBarItem] 在 [items] 中的索引。

### elevation

此 [BottomNavigationBar] 的 z 轴坐标。

如果为空，默认为 `8.0`。

{@macro material_ui.material.elevation}

### enableFeedback

检测到手势时是否应提供声音和/或触觉反馈。

例如，在 Android 上，当启用反馈时，点击会产生咔嗒声，长按会产生短暂振动。

另请参阅：

- [Feedback]，用于为特定操作提供平台特定的反馈。

### fixedColor

无设置器
[selectedItemColor] 的值。

此获取器仅为向后兼容而存在，推荐使用 [selectedItemColor] 属性。

### iconSize

所有 [BottomNavigationBarItem] 图标的大小。

更多信息请参阅 [BottomNavigationBarItem.icon]。

### items

定义排列在底部导航栏中的按钮条目的外观。

### landscapeLayout

当外层的 [MediaQueryData.orientation] 为 [Orientation.landscape] 时，栏中 [items] 的排布方式。

支持以下几种取值：

- [BottomNavigationBarLandscapeLayout.spread] —— 条目均匀分布并铺满可用宽度。每个条目的标签和图标以列的形式排列。
- [BottomNavigationBarLandscapeLayout.centered] —— 条目在一行内均匀分布，但只占用与纵向方向下相同的宽度。这一行条目在可用宽度内居中显示。每个条目的标签和图标以列的形式排列。
- [BottomNavigationBarLandscapeLayout.linear] —— 条目均匀分布，且每个条目的图标和标签以行而非列的形式对齐。

如果此属性为空，则使用外层 [BottomNavigationBarThemeData.landscapeLayout] 的值。如果该属性也为空，则使用 [BottomNavigationBarLandscapeLayout.spread]。

此属性默认为空。

另请参阅：

- [ThemeData.bottomNavigationBarTheme] —— 可用于为整个应用指定底部导航栏的默认值。
- [BottomNavigationBarTheme] —— 可用于为某个组件子树指定底部导航栏的默认值。
- [MediaQuery.orientationOf] —— 可用于确定当前方向。

### mouseCursor

鼠标指针进入或悬停在条目上时的光标样式。

如果 [mouseCursor] 是 [WidgetStateMouseCursor]，其 `resolve` 方法可以根据 [WidgetState.selected] 是否处于激活状态来定义光标的外观。

如果为空，则使用 [BottomNavigationBarThemeData.mouseCursor] 的值。如果该值也为空，则使用 [WidgetStateMouseCursor.clickable]。

### onTap

当 [items] 中的某一项被点击时调用。

创建此底部导航栏的有状态组件需要跟踪选中的 [BottomNavigationBarItem] 的索引，并调用 `setState` 以新的 [currentIndex] 重建底部导航栏。

### selectedFontSize

[BottomNavigationBarItem] 标签被选中时的字体大小。

如果 [selectedLabelStyle] 的 [TextStyle.fontSize] 非空，将优先使用它。

默认为 `14.0`。

### selectedIconTheme

当前选中的 [BottomNavigationBarItem.icon] 的图标大小、透明度和颜色。

如果未提供此属性，大小默认为 [iconSize]，颜色默认为 [selectedItemColor]。

如果提供了此字段，必须包含非空的 [IconThemeData.size] 和 [IconThemeData.color] 属性。此外，如果提供了此字段，也必须提供 [unselectedIconTheme]。

### selectedItemColor

选中的 [BottomNavigationBarItem.icon] 和 [BottomNavigationBarItem.label] 的颜色。

如果为空，则使用环境中的 [BottomNavigationBarThemeData.selectedItemColor]。如果该值也为空，当 [ThemeData.brightness] 为 [Brightness.light] 时使用 [ColorScheme.primary]，为 [Brightness.dark] 时使用 [ColorScheme.secondary]。

### selectedLabelStyle

[BottomNavigationBarItem] 标签被选中时的 [TextStyle]。

### showSelectedLabels

是否为选中的 [BottomNavigationBarItem] 显示标签。

### showUnselectedLabels

是否为未选中的 [BottomNavigationBarItem] 显示标签。

### type

定义 [BottomNavigationBar] 的布局和行为。

有关不同类型含义的说明，请参阅 [BottomNavigationBarType] 的文档。

### unselectedFontSize

[BottomNavigationBarItem] 标签未选中时的字体大小。

如果 [unselectedLabelStyle] 的 [TextStyle.fontSize] 非空，将优先使用它。

默认为 `12.0`。

### unselectedIconTheme

当前未选中的 [BottomNavigationBarItem.icon] 的图标大小、透明度和颜色。

如果未提供此属性，大小默认为 [iconSize]，颜色默认为 [unselectedItemColor]。

如果提供了此字段，必须包含非空的 [IconThemeData.size] 和 [IconThemeData.color] 属性。此外，如果提供了此字段，也必须提供 [selectedIconTheme]。

### unselectedItemColor

未选中的 [BottomNavigationBarItem.icon] 和 [BottomNavigationBarItem.label] 的颜色。

如果为空，则使用环境中的 [BottomNavigationBarThemeData.unselectedItemColor]。如果该值也为空，则使用 [ThemeData.unselectedWidgetColor]。

### unselectedLabelStyle

[BottomNavigationBarItem] 标签未选中时的 [TextStyle]。

### useLegacyColorScheme

此标志控制 [BottomNavigationBar] 如何使用 [selectedIconTheme]、[unselectedIconTheme]、[selectedItemColor]、[unselectedItemColor] 提供的颜色。默认值为 `true`，因为新的主题逻辑属于破坏性变更。要启用新的主题逻辑，请将此标志设置为 `false`。
