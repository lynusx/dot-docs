---
title: TabBar
slug: TabBar-class
---

一个 Material Design 主标签栏。

主标签放置在顶部应用栏下方内容面板的顶部，用于显示主要的内容目的地。

通常作为 [AppBar] 的 [AppBar.bottom] 部分创建，并与 [TabBarView] 搭配使用。

可以在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=POtoEH-5l40)上进一步了解 [TabBar]。

如果未提供 [TabController]，则必须改为提供一个 [DefaultTabController] 祖先节点。标签控制器的 [TabController.length] 必须等于 [tabs] 列表的长度，也必须等于 [TabBarView.children] 列表的长度。

祖先节点中必须有一个 [Material] 组件。

如果当前上下文中设置了 [TabBarThemeData]，则会使用其中的值。

<callout-box>

此示例展示了如何使用 [DefaultTabController] 实现 [TabBar] 和 [TabBarView]。每个 [Tab] 按书写顺序对应 [TabBarView] 的一个子组件。

{@macro material_ui.dartpad_guide}

{@example /example/lib/tabs/tab_bar.0.dart#body}

</callout-box>

<callout-box>

也可以使用 [TabController] 来实现 [TabBar]，它提供了更多选项来控制 [TabBar] 和 [TabBarView] 的行为。下面演示了如何用它代替 [DefaultTabController]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/tabs/tab_bar.1.dart#body}

</callout-box>

<callout-box>

此示例展示了嵌套的 Material 3 [TabBar]。它由一个主标签栏、以及嵌套在其中的一个次标签栏组成。主标签栏使用 [DefaultTabController]，而次标签栏使用 [TabController]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/tabs/tab_bar.2.dart#body}

</callout-box>

<callout-box>

此示例展示了如何根据 [TabBar] 中的滚动应用自定义行为。它在 [NotificationListener] 回调中利用滚动通知（[ScrollMetricsNotification] 和 [ScrollNotification]）监听滚动偏移量，从而可以根据获取到的偏移量自定义界面。

{@macro material_ui.dartpad_guide}

{@example /example/lib/tabs/tab_bar.3.dart#body}

</callout-box>

另请参阅：

- [TabBar.secondary]，用于创建次标签栏。
- [TabBarView]，用于显示与每个标签对应的页面视图。
- [TabController]，用于协调 [TabBar] 与 [TabBarView] 之间的标签选中状态。
- https://m3.material.io/components/tabs/overview，Material 3 标签栏规范。

## 构造函数

### new

```dart
const TabBar({
  super.key,
  required List<Widget> tabs,
  TabController? controller,
  TabBarScrollController? scrollController,
  bool isScrollable = false,
  EdgeInsetsGeometry? padding,
  Color? indicatorColor,
  bool automaticIndicatorColorAdjustment = true,
  double indicatorWeight = 2.0,
  EdgeInsetsGeometry indicatorPadding = EdgeInsets.zero,
  Decoration? indicator,
  TabBarIndicatorSize? indicatorSize,
  Color? dividerColor,
  double? dividerHeight,
  Color? labelColor,
  TextStyle? labelStyle,
  EdgeInsetsGeometry? labelPadding,
  Color? unselectedLabelColor,
  TextStyle? unselectedLabelStyle,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  WidgetStateProperty<Color?>? overlayColor,
  MouseCursor? mouseCursor,
  bool? enableFeedback,
  ValueChanged<int>? onTap,
  TabValueChanged<bool>? onHover,
  TabValueChanged<bool>? onFocusChange,
  ScrollPhysics? physics,
  InteractiveInkFeatureFactory? splashFactory,
  BorderRadius? splashBorderRadius,
  TabAlignment? tabAlignment,
  TextScaler? textScaler,
  TabIndicatorAnimation? indicatorAnimation,
})
```

创建一个 Material Design 主标签栏。

[tabs] 参数的长度必须与 [controller] 的 [TabController.length] 一致。

如果未提供 [TabController]，则祖先节点中必须有一个 [DefaultTabController]。

[indicatorWeight] 参数默认值为 2。

[indicatorPadding] 参数默认值为 [EdgeInsets.zero]。

如果 [indicator] 非空，或由 [TabBarTheme] 提供，则忽略 [indicatorColor]。

当提供了自定义 [indicator] 时，[indicatorWeight] 不会影响指示器的视觉外观，但仍可能用于计算 TabBar 的首选大小。

### secondary

```dart
const TabBar.secondary({
  super.key,
  required List<Widget> tabs,
  TabController? controller,
  TabBarScrollController? scrollController,
  bool isScrollable = false,
  EdgeInsetsGeometry? padding,
  Color? indicatorColor,
  bool automaticIndicatorColorAdjustment = true,
  double indicatorWeight = 2.0,
  EdgeInsetsGeometry indicatorPadding = EdgeInsets.zero,
  Decoration? indicator,
  TabBarIndicatorSize? indicatorSize,
  Color? dividerColor,
  double? dividerHeight,
  Color? labelColor,
  TextStyle? labelStyle,
  EdgeInsetsGeometry? labelPadding,
  Color? unselectedLabelColor,
  TextStyle? unselectedLabelStyle,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  WidgetStateProperty<Color?>? overlayColor,
  MouseCursor? mouseCursor,
  bool? enableFeedback,
  ValueChanged<int>? onTap,
  TabValueChanged<bool>? onHover,
  TabValueChanged<bool>? onFocusChange,
  ScrollPhysics? physics,
  InteractiveInkFeatureFactory? splashFactory,
  BorderRadius? splashBorderRadius,
  TabAlignment? tabAlignment,
  TextScaler? textScaler,
  TabIndicatorAnimation? indicatorAnimation,
})
```

创建一个 Material Design 次标签栏。

次标签用于在某个内容区域内进一步区分相关内容并建立层级关系。

<callout-box>

此示例展示了嵌套的 Material 3 [TabBar]。它由一个主标签栏、以及嵌套在其中的一个次标签栏组成。主标签栏使用 [DefaultTabController]，而次标签栏使用 [TabController]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/tabs/tab_bar.2.dart#body}

</callout-box>

另请参阅：

- [TabBar]，用于创建主标签栏。
- [TabBarView]，用于显示与每个标签对应的页面视图。
- [TabController]，用于协调 [TabBar] 与 [TabBarView] 之间的标签选中状态。
- https://m3.material.io/components/tabs/overview，Material 3 标签栏规范。

## 实例属性

### automaticIndicatorColorAdjustment

此标签栏是否应自动调整 [indicatorColor]。

此属性的默认值为 true。

如果 [automaticIndicatorColorAdjustment] 为 true，那么当 [indicatorColor] 与父级 [Material] 组件的 [Material.color] 相同时，[indicatorColor] 会被自动调整为 [Colors.white]。

### controller

此组件的选中状态和动画状态。

如果未提供 [TabController]，则使用 [DefaultTabController.of] 的值。

### dividerColor

分隔线的颜色。

如果 [dividerColor] 为 [Colors.transparent]，则不会绘制分隔线。

如果为 null 且 [ThemeData.useMaterial3] 为 false，则使用 [TabBarThemeData.dividerColor] 的颜色。如果该值也为 null 且 [ThemeData.useMaterial3] 为 true，则使用 [ColorScheme.outlineVariant]，否则不会绘制分隔线。

### dividerHeight

分隔线的高度。

如果 [dividerHeight] 为 0 或负数，则不会绘制分隔线。

如果为 null 且 [ThemeData.useMaterial3] 为 true，则使用 [TabBarThemeData.dividerHeight]。如果该值也为 null 且 [ThemeData.useMaterial3] 为 true，则使用 1.0。否则不会绘制分隔线。

### dragStartBehavior

{@macro flutter.widgets.scrollable.dragStartBehavior}

### enableFeedback

检测到的手势是否应提供声音和（或）触感反馈。

例如在 Android 上，启用反馈后点击会产生咔哒声，长按会产生短促振动。

默认值为 true。

### indicator

定义选中标签指示器的外观。

如果指定了 [indicator]，或由 [TabBarThemeData] 提供，则忽略 [indicatorColor] 和 [indicatorWeight] 属性。

默认的下划线样式选中标签指示器可以通过 [UnderlineTabIndicator] 定义。

指示器的大小基于标签的边界。如果 [indicatorSize] 为 [TabBarIndicatorSize.tab]，标签的边界与该标签在标签栏中所占的空间同宽。如果 [indicatorSize] 为 [TabBarIndicatorSize.label]，则标签的边界仅与标签组件本身同宽。

另请参阅：

- [splashBorderRadius]，定义水波纹的裁剪半径，通常与 [BoxDecoration.borderRadius] 搭配使用。

### indicatorAnimation

指定标签指示器的动画行为。

如果为 null，则使用 [TabBarThemeData.indicatorAnimation] 的值。如果该值也为 null，则当 [indicatorSize] 为 [TabBarIndicatorSize.tab] 时标签指示器以线性方式进行动画，否则当 [indicatorSize] 为 [TabBarIndicatorSize.label] 时以弹性效果进行动画。

<callout-box>

此示例展示了如何使用 [indicatorAnimation] 属性自定义标签指示器的动画行为。

{@macro material_ui.dartpad_guide}

{@example /example/lib/tabs/tab_bar.indicator_animation.0.dart#body}

</callout-box>

另请参阅：

- [TabIndicatorAnimation]，用于指定标签指示器的动画行为。

### indicatorColor

选中标签下方出现的线条颜色。

如果此参数为 null，则使用主题的 indicatorColor 属性的值。

如果指定了 [indicator]，或由 [TabBarThemeData] 提供，则忽略此属性。

### indicatorPadding

指示器的内边距。

此属性的默认值为 [EdgeInsets.zero]。

对于 [isScrollable] 的标签栏，指定 [kTabLabelPadding] 会使指示器与 [Tab] 组件的文本对齐，适用于除最短的 [Tab.text] 取值之外的所有情况。

### indicatorSize

定义如何计算选中标签指示器的大小。

如果 [indicatorSize] 为 [TabBarIndicatorSize.tab]（默认值），选中标签指示器的大小相对于标签的整体边界定义；如果为 [TabBarIndicatorSize.label]，则相对于标签组件本身的边界定义。

可以通过 [indicatorColor]、[indicatorWeight]、[indicatorPadding] 和 [indicator] 属性进一步细化选中标签的位置外观。

### indicatorWeight

选中标签下方出现的线条粗细。

此参数的值必须大于 0。

如果 [ThemeData.useMaterial3] 为 true 且使用 [TabBar] 创建主标签栏，默认值为 3.0。如果提供的值小于 3.0，则使用默认值。

如果 [ThemeData.useMaterial3] 为 true 且使用 [TabBar.secondary] 创建次标签栏，默认值为 2.0。

如果 [ThemeData.useMaterial3] 为 false，默认值为 2.0。

如果指定了 [indicator]，或由 [TabBarThemeData] 提供，则忽略此属性。

### isScrollable

此标签栏是否可以水平滚动。

如果 [isScrollable] 为 true，每个标签的宽度会根据其标签内容所需的宽度确定，整个 [TabBar] 可滚动。否则，每个标签会平均分配可用空间。

### labelColor

选中标签内容的颜色。

如果为 null，则使用 [TabBarThemeData.labelColor]。如果该值也为 null 且 [ThemeData.useMaterial3] 为 true，则使用 [ColorScheme.primary]，否则使用 [ThemeData.primaryTextTheme] 的 [TextTheme.bodyLarge] 文本颜色。

如果 [labelColor]（或为 null 时的 [TabBarThemeData.labelColor]）是一个 [WidgetStateColor]，那么标签的实际颜色将取决于 [WidgetState.selected] 状态，也就是取决于 [Tab] 是否被选中，此时即使 [unselectedLabelColor] 非空也会被忽略。

指定此颜色或 [TabBarThemeData.labelColor] 时，会覆盖 [labelStyle] 或 [TabBarThemeData.labelStyle] 中指定的 [TextStyle.color]。

另请参阅：

- [unselectedLabelColor]，未选中标签内容的颜色。

### labelPadding

添加到每个标签内容的内边距。

如果一部分标签同时具有图标和文本，另一部分标签只有图标或只有文本，此内边距会在垂直方向上进行调整，以为所有标签提供统一的内边距。

如果此属性为 null，则使用 [kTabLabelPadding]。

### labelStyle

选中标签内容的文本样式。

当未指定 [labelColor] 或 [TabBarThemeData.labelColor] 时，会使用 [labelStyle] 和 [TabBarThemeData.labelStyle] 中指定的颜色来设置标签内容的样式。

如果 [unselectedLabelStyle] 为 null，则选中和未选中的标签内容都将使用此文本样式。

如果此属性为 null，则使用 [TabBarThemeData.labelStyle]。

如果该值也为 null 且 [ThemeData.useMaterial3] 为 true，则使用 [TextTheme.titleSmall]，否则使用 [ThemeData.primaryTextTheme] 的 [TextTheme.bodyLarge] 定义的文本样式。

### mouseCursor

{@template material_ui.tabs.mouseCursor}
鼠标指针进入或悬停在单个标签组件上方时使用的光标。

如果 [mouseCursor] 是一个 [WidgetStateMouseCursor]，则会通过 [WidgetStateProperty.resolve] 针对以下 [WidgetState] 取值进行解析：

- [WidgetState.selected]。
  {@endtemplate}

如果为 null，则使用 [TabBarThemeData.mouseCursor] 的值。如果该值也为 null，则使用 [WidgetStateMouseCursor.clickable]。

### onFocusChange

一个可选回调，在 [TabBar] 中某个 [Tab] 的焦点状态发生变化时调用。

在位于 `index` 处的 [Tab] 对应的节点获得或失去焦点时调用。

如果该节点为位于 `index` 处的 [Tab] 获得了焦点，传给回调的值为 true；如果已失去焦点，则为 false。

当焦点直接从一个标签移动到另一个标签时，此回调会被调用两次：第一次表示最初获得焦点的标签失去焦点，第二次表示下一个标签获得焦点。

<callout-box>

此示例展示了如何根据所处 [TabBar] 中的焦点遍历来自定义某个 [Tab]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/tabs/tab_bar.onFocusChange.dart#body}

</callout-box>

### onHover

一个可选回调，在 [TabBar] 中某个 [Tab] 的悬停状态发生变化时调用。

在指针进入或离开 [Tab] 的墨水响应区域时调用。

如果指针已进入位于 `index` 处的 [Tab]，传给回调的值为 true；如果指针已离开，则为 false。

当悬停直接从一个标签移动到另一个标签时，此回调会被调用两次：第一次表示悬停离开最初的标签，第二次表示指针进入并悬停在下一个标签上。

<callout-box>

此示例展示了如何响应对 [TabBar] 的悬停来自定义某个 [Tab]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/tabs/tab_bar.onHover.dart#body}

</callout-box>

### onTap

一个可选回调，在 [TabBar] 被点击时调用。

此回调会应用于发生点击的标签的索引。

此回调不会影响点击的默认处理逻辑。它适用于希望在标签被点击时执行一些额外操作的应用程序，即使该次点击并未改变 TabController 的索引也是如此。TabBar 的 [onTap] 回调不应对 TabController 进行修改，因为这会干扰默认的点击处理逻辑。

### overlayColor

定义墨水响应的聚焦、悬停和水波纹颜色。

如果非空，会针对 [WidgetState.focused]、[WidgetState.hovered]、[WidgetState.pressed] 之一进行解析。

根据当前的 Material Design 规范，[WidgetState.pressed] 会触发一次涟漪效果（即水波纹）。

如果叠加层颜色为 null 或解析结果为 null，那么当 [ThemeData.useMaterial3] 为 false 时，会改用 [InkResponse.focusColor]、[InkResponse.hoverColor]、[InkResponse.splashColor] 和 [InkResponse.highlightColor] 的默认值。如果 [ThemeData.useMaterial3] 为 true，默认值如下：

- 选中状态：
- 按下 - ThemeData.colorScheme.primary(0.1)
- 悬停 - ThemeData.colorScheme.primary(0.08)
- 聚焦 - ThemeData.colorScheme.primary(0.1)
- 按下 - ThemeData.colorScheme.primary(0.1)
- 悬停 - ThemeData.colorScheme.onSurface(0.08)
- 聚焦 - ThemeData.colorScheme.onSurface(0.1)

### padding

标签栏内缩的空间大小。

当 [isScrollable] 为 false 时，效果与将 [TabBar] 包裹在一个 [Padding] 组件中相同。当 [isScrollable] 为 true 时，可滚动区域本身会被内缩，使内边距能随标签栏一起滚动，而不是包裹在标签栏外部。

### physics

[TabBar] 的滚动视图应如何响应用户输入。

例如，决定用户停止拖动滚动视图后其如何继续进行动画。

默认与平台惯例保持一致。

### preferredSize

重写
无 setter
一个高度取决于标签是否同时具有图标和文本的大小。

[AppBar] 使用此大小来计算自身的首选大小。

### scrollController

此 [TabBar] 所使用的 [TabBarScrollController]。

可以使用此控制器来操纵 [TabBar] 的滚动位置。

### splashBorderRadius

定义超出标签边界扩散的水波纹的裁剪半径。

这在需要与作为 [indicator] 提供的 [BoxDecoration.borderRadius] 保持一致时会很有用。

```dart
TabBar(
  indicator: BoxDecoration(
    borderRadius: BorderRadius.circular(40),
  ),
  splashBorderRadius: BorderRadius.circular(40),
  tabs: const <Widget>[
    // ...
  ],
)
```

如果此属性为 null，则按 [BorderRadius.zero] 处理。

### splashFactory

创建标签栏的 [InkWell] 水波纹工厂，用于定义响应点击时出现的"墨水"水波纹的外观。

使用 [NoSplash.splashFactory] 可以禁用墨水水波纹的渲染。例如，若要同时禁用水波纹以及悬停/按下叠加层，但保留键盘聚焦叠加层：

```dart
TabBar(
  splashFactory: NoSplash.splashFactory,
  overlayColor: WidgetStateProperty.resolveWith<Color?>(
    (Set<WidgetState> states) {
      return states.contains(WidgetState.focused) ? null : Colors.transparent;
    },
  ),
  tabs: const <Widget>[
    // ...
  ],
)
```

### tabAlignment

指定 [TabBar] 内各标签的水平对齐方式。

如果 [TabBar.isScrollable] 为 false，则仅支持 [TabAlignment.fill] 和 [TabAlignment.center]，否则会抛出异常。

如果 [TabBar.isScrollable] 为 true，则仅支持 [TabAlignment.start]、[TabAlignment.startOffset] 和 [TabAlignment.center]，否则会抛出异常。

如果为 null，则使用 [TabBarThemeData.tabAlignment] 的值。

如果 [TabBarThemeData.tabAlignment] 为 null 且 [ThemeData.useMaterial3] 为 true，那么当 [isScrollable] 为 true 时使用 [TabAlignment.startOffset]，否则使用 [TabAlignment.fill]。

如果 [TabBarThemeData.tabAlignment] 为 null 且 [ThemeData.useMaterial3] 为 false，那么当 [isScrollable] 为 true 时使用 [TabAlignment.center]，否则使用 [TabAlignment.fill]。

### tabHasTextAndIcon

无 setter
返回 [TabBar] 中是否包含同时具有文本和图标的标签。

[TabBar] 使用此属性，在部分标签同时具有文本和图标、另一部分标签只有文本或只有图标的情况下，为所有标签提供统一的内边距。

### tabs

通常是一组两个或以上的 [Tab] 组件。

此列表的长度必须与 [controller] 的 [TabController.length] 一致，也必须与 [TabBarView.children] 列表的长度一致。

### textScaler

指定 [Tab] 标签内容的文本缩放行为。

如果为 null，则使用 [TabBarThemeData.textScaler] 的值。如果该值也为 null，则文本缩放行为由所处环境中 [MediaQuery] 的 [MediaQueryData.textScaler] 决定；如果作用域内没有 [MediaQuery]，则为 1.0。

另请参阅：

- [TextScaler]，用于根据设备的文本缩放系数对文本进行缩放。

### unselectedLabelColor

未选中标签内容的颜色。

如果 [labelColor]（或为 null 时的 [TabBarThemeData.labelColor]）是一个 [WidgetStateColor]，那么即使 [unselectedLabelColor] 非空，未选中的标签也会以该 [WidgetStateColor] 针对未选中状态解析出的颜色渲染。

如果为 null，则使用 [TabBarThemeData.unselectedLabelColor]。如果该值也为 null 且 [ThemeData.useMaterial3] 为 true，则使用 [ColorScheme.onSurfaceVariant]，否则未选中标签内容会以 [labelColor] 的 70% 不透明度渲染。

指定此颜色或 [TabBarThemeData.unselectedLabelColor] 时，会覆盖 [unselectedLabelStyle] 或 [TabBarThemeData.unselectedLabelStyle] 中指定的 [TextStyle.color]。

另请参阅：

- [labelColor]，选中标签内容的颜色。

### unselectedLabelStyle

未选中标签内容的文本样式。

当未指定 [unselectedLabelColor] 或 [TabBarThemeData.unselectedLabelColor] 时，会使用 [unselectedLabelStyle] 和 [TabBarThemeData.unselectedLabelStyle] 中指定的颜色来设置标签内容的样式。

如果此属性为 null，则使用 [TabBarThemeData.unselectedLabelStyle]。

如果该值也为 null 且 [ThemeData.useMaterial3] 为 true，则使用 [TextTheme.titleSmall]，否则使用 [labelStyle] 的值。如果 [labelStyle] 为 null，则使用 [ThemeData.primaryTextTheme] 的 [TextTheme.bodyLarge] 定义的文本样式。
