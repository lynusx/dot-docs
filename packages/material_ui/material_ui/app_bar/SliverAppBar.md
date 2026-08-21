---
title: SliverAppBar
slug: SliverAppBar-class
---

一个能与 [CustomScrollView] 集成的 Material Design 应用栏。

应用栏由一个工具栏和其他一些可能存在的组件构成，比如 [TabBar] 和 [FlexibleSpaceBar]。应用栏通常会通过 [IconButton] 展示一个或多个常用操作，这些操作后面可以选择性地跟一个 [PopupMenuButton]，用于放置不常用的操作。

在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=R9C5KMJKluE) 上了解更多关于 [SliverAppBar] 的内容。

Sliver 应用栏通常作为 [CustomScrollView] 的第一个子组件使用，使应用栏能与滚动视图集成，从而可以根据滚动偏移改变高度，或浮动在滚动视图的其他内容之上。如果需要屏幕顶部固定高度的应用栏，请参阅用在 [Scaffold.appBar] 插槽中的 [AppBar]。

AppBar 会在 [bottom]（如果有的话）上方显示工具栏中的 [leading]、[title] 和 [actions]。如果指定了 [flexibleSpace] 组件，它会被叠放在工具栏和 bottom 组件的后面。

<callout-box>

以下是一个可以放入 [CustomScrollView] 的 [CustomScrollView.slivers] 列表中的示例：

```dart
SliverAppBar(
  expandedHeight: 150.0,
  flexibleSpace: const FlexibleSpaceBar(
    title: Text('Available seats'),
  ),
  actions: <Widget>[
    IconButton(
      icon: const Icon(Icons.add_circle),
      tooltip: 'Add new entry',
      onPressed: () { /* ... */ },
    ),
  ]
)
```

</callout-box>

<callout-box>

以下示例展示了使用 [stretch] 和 [onStretchTrigger] 时 [SliverAppBar] 的效果。

{@macro material_ui.dartpad_guide}

{@example /example/lib/app_bar/sliver_app_bar.4.dart#body}

</callout-box>

<callout-box>

此示例展示了 [SliverAppBar] 在使用 [pinned]、[snap] 和 [floating] 参数时的行为。

{@macro material_ui.dartpad_guide}

{@example /example/lib/app_bar/sliver_app_bar.1.dart#body}

</callout-box>

## 动画示例

以下动画展示了不同配置的应用栏在用户先向上滚动再向下滚动时的行为。

- [floating]: false，[pinned]: false，[snap]: false 的应用栏：
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar.mp4}

- [floating]: true，[pinned]: false，[snap]: false 的应用栏：
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar_floating.mp4}

- [floating]: true，[pinned]: false，[snap]: true 的应用栏：
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar_floating_snap.mp4}

- [floating]: true，[pinned]: true，[snap]: false 的应用栏：
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar_pinned_floating.mp4}

- [floating]: true，[pinned]: true，[snap]: true 的应用栏：
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar_pinned_floating_snap.mp4}

- [floating]: false，[pinned]: true，[snap]: false 的应用栏：
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar_pinned.mp4}

只有当 [floating] 也为 true 时，[snap] 属性才能设为 true。

另请参阅：

- [CustomScrollView]：将 [SliverAppBar] 集成到其滚动中。
- [AppBar]：用于 [Scaffold.appBar] 的固定高度应用栏。
- [TabBar]：如果屏幕包含以标签页排列的多个页面，通常会放在 [AppBar] 的 [bottom] 插槽中。
- [IconButton]：与 [actions] 搭配使用，在应用栏上显示按钮。
- [PopupMenuButton]：通过 [actions] 在应用栏上显示弹出菜单。
- [FlexibleSpaceBar]：当应用栏可以展开和折叠时，与 [flexibleSpace] 搭配使用。
- <https://material.io/design/components/app-bars-top.html>

## 构造函数

### new

```dart
const SliverAppBar({
  super.key,
  Widget? leading,
  bool automaticallyImplyLeading = true,
  Widget? title,
  List<Widget>? actions,
  bool automaticallyImplyActions = true,
  Widget? flexibleSpace,
  PreferredSizeWidget? bottom,
  double? elevation,
  double? scrolledUnderElevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  bool forceElevated = false,
  Color? backgroundColor,
  Color? foregroundColor,
  IconThemeData? iconTheme,
  IconThemeData? actionsIconTheme,
  bool primary = true,
  bool? centerTitle,
  bool excludeHeaderSemantics = false,
  double? titleSpacing,
  double? collapsedHeight,
  double? expandedHeight,
  bool floating = false,
  bool pinned = false,
  bool snap = false,
  bool stretch = false,
  double stretchTriggerOffset = 100.0,
  AsyncCallback? onStretchTrigger,
  ShapeBorder? shape,
  double toolbarHeight = kToolbarHeight,
  double? leadingWidth,
  TextStyle? toolbarTextStyle,
  TextStyle? titleTextStyle,
  SystemUiOverlayStyle? systemOverlayStyle,
  bool forceMaterialTransparency = false,
  bool useDefaultSemanticsOrder = true,
  Clip? clipBehavior,
  EdgeInsetsGeometry? actionsPadding,
})
```

创建一个可以放置在 [CustomScrollView] 中的 Material Design 应用栏。

### large

```dart
const SliverAppBar.large({
  super.key,
  Widget? leading,
  bool automaticallyImplyLeading = true,
  Widget? title,
  List<Widget>? actions,
  bool automaticallyImplyActions = true,
  Widget? flexibleSpace,
  PreferredSizeWidget? bottom,
  double? elevation,
  double? scrolledUnderElevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  bool forceElevated = false,
  Color? backgroundColor,
  Color? foregroundColor,
  IconThemeData? iconTheme,
  IconThemeData? actionsIconTheme,
  bool primary = true,
  bool? centerTitle,
  bool excludeHeaderSemantics = false,
  double? titleSpacing,
  double? collapsedHeight,
  double? expandedHeight,
  bool floating = false,
  bool pinned = true,
  bool snap = false,
  bool stretch = false,
  double stretchTriggerOffset = 100.0,
  AsyncCallback? onStretchTrigger,
  ShapeBorder? shape,
  double toolbarHeight = _LargeScrollUnderFlexibleConfig.collapsedHeight,
  double? leadingWidth,
  TextStyle? toolbarTextStyle,
  TextStyle? titleTextStyle,
  SystemUiOverlayStyle? systemOverlayStyle,
  bool forceMaterialTransparency = false,
  bool useDefaultSemanticsOrder = true,
  Clip? clipBehavior,
  EdgeInsetsGeometry? actionsPadding,
})
```

创建一个可以放置在 [CustomScrollView] 中的 Material Design large 顶部应用栏。

返回一个使用 Material 3 定义的 large 顶部应用栏合适默认值配置的 [SliverAppBar]。它一开始处于完全展开状态，标题位于图标主行下方的区域。当 [CustomScrollView] 滚动时，标题会滚动到主行下方。当完全折叠时，主行上会淡入一个较小版本的标题。再次展开时会发生相反的过程。

<callout-box>

此示例展示了如何在 [CustomScrollView] 中使用 [SliverAppBar.large]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/app_bar/sliver_app_bar.3.dart#body}

</callout-box>

另请参阅：

- [AppBar]：用于 small 或居中对齐的顶部应用栏。
- [SliverAppBar.medium]：用于 medium 顶部应用栏。
- https://m3.material.io/components/top-app-bar/overview，Material 3 应用栏规范。

### medium

```dart
const SliverAppBar.medium({
  super.key,
  Widget? leading,
  bool automaticallyImplyLeading = true,
  Widget? title,
  List<Widget>? actions,
  bool automaticallyImplyActions = true,
  Widget? flexibleSpace,
  PreferredSizeWidget? bottom,
  double? elevation,
  double? scrolledUnderElevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  bool forceElevated = false,
  Color? backgroundColor,
  Color? foregroundColor,
  IconThemeData? iconTheme,
  IconThemeData? actionsIconTheme,
  bool primary = true,
  bool? centerTitle,
  bool excludeHeaderSemantics = false,
  double? titleSpacing,
  double? collapsedHeight,
  double? expandedHeight,
  bool floating = false,
  bool pinned = true,
  bool snap = false,
  bool stretch = false,
  double stretchTriggerOffset = 100.0,
  AsyncCallback? onStretchTrigger,
  ShapeBorder? shape,
  double toolbarHeight = _MediumScrollUnderFlexibleConfig.collapsedHeight,
  double? leadingWidth,
  TextStyle? toolbarTextStyle,
  TextStyle? titleTextStyle,
  SystemUiOverlayStyle? systemOverlayStyle,
  bool forceMaterialTransparency = false,
  bool useDefaultSemanticsOrder = true,
  Clip? clipBehavior,
  EdgeInsetsGeometry? actionsPadding,
})
```

创建一个可以放置在 [CustomScrollView] 中的 Material Design medium 顶部应用栏。

返回一个使用 Material 3 定义的 medium 顶部应用栏合适默认值配置的 [SliverAppBar]。它一开始处于完全展开状态，标题位于图标主行下方的区域。当 [CustomScrollView] 滚动时，标题会滚动到主行下方。当完全折叠时，主行上会淡入一个较小版本的标题。再次展开时会发生相反的过程。

<callout-box>

此示例展示了如何在 [CustomScrollView] 中使用 [SliverAppBar.medium]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/app_bar/sliver_app_bar.2.dart#body}

</callout-box>

另请参阅：

- [AppBar]：用于 small 或居中对齐的顶部应用栏。
- [SliverAppBar.large]：用于 large 顶部应用栏。
- https://m3.material.io/components/top-app-bar/overview，Material 3 应用栏规范。

## 实例属性

### actions

{@macro material_ui.appbar.actions}

此属性用于配置 [AppBar]。

### actionsIconTheme

{@macro material_ui.appbar.actionsIconTheme}

此属性用于配置 [AppBar]。

### actionsPadding

{@macro material_ui.appbar.actionsPadding}

此属性用于配置 [AppBar]。

### automaticallyImplyActions

{@macro material_ui.appbar.automaticallyImplyActions}

此属性用于配置 [AppBar]。

### automaticallyImplyLeading

{@macro material_ui.appbar.automaticallyImplyLeading}

此属性用于配置 [AppBar]。

### backgroundColor

{@macro material_ui.appbar.backgroundColor}

此属性用于配置 [AppBar]。

### bottom

{@macro material_ui.appbar.bottom}

此属性用于配置 [AppBar]。

### centerTitle

{@macro material_ui.appbar.centerTitle}

此属性用于配置 [AppBar]。

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

### collapsedHeight

定义应用栏折叠时的高度。

默认情况下，折叠高度为 [toolbarHeight]。如果指定了 [bottom] 组件，则会把其 [PreferredSizeWidget.preferredSize] 的高度加进来。如果 [primary] 为 true，还会加上 [MediaQuery] 的顶部内边距，即 [MediaQueryData.padding] 的 [EdgeInsets.top]。

如果 [pinned] 和 [floating] 均为 true，且设置了 [bottom]，默认折叠高度仅为 [PreferredSizeWidget.preferredSize] 的高度加上 [MediaQuery] 的顶部内边距。

### elevation

{@macro material_ui.appbar.elevation}

此属性用于配置 [AppBar]。

### excludeHeaderSemantics

{@macro material_ui.appbar.excludeHeaderSemantics}

此属性用于配置 [AppBar]。

### expandedHeight

应用栏完全展开时的大小。

默认情况下，是工具栏与 bottom 组件（如果有的话）的高度之和。如果指定了 [flexibleSpace] 组件，这个高度应足够容纳该组件的内容。

这不包括状态栏高度（如果 [primary] 为 true，状态栏高度会被自动包含进来）。

### flexibleSpace

{@macro material_ui.appbar.flexibleSpace}

此属性用于配置 [AppBar]。

### floating

用户一朝着应用栏方向滚动，应用栏是否就应变为可见。

否则，用户需要滚动到滚动视图顶部附近才能显示应用栏。

如果 [snap] 为 true，则暴露应用栏的滚动会触发一个将整个应用栏滑入视图的动画。类似地，如果滚动导致应用栏消失，该动画会将它完全滑出视图。

## 动画示例

以下动画展示了应用栏在此属性不同取值下的滚动行为变化。

- [floating] 设为 false 的应用栏：
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar.mp4}
- [floating] 设为 true 的应用栏：
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar_floating.mp4}

另请参阅：

- [SliverAppBar]：查看此属性与 [pinned]、[snap] 结合时更改应用栏行为的更多动画示例。

### forceElevated

即使内容没有滚动到 [AppBar] 下方，是否仍显示与 [elevation] 相符的阴影。

默认为 false，即只有当 [AppBar] 显示在滚动到其下方的内容之上时，才应用 [elevation]。

设为 true 时，会无条件应用 [elevation]。

当 [elevation] 为零时会被忽略。

### forceMaterialTransparency

{@macro material_ui.appbar.forceMaterialTransparency}

此属性用于配置 [AppBar]。

### foregroundColor

{@macro material_ui.appbar.foregroundColor}

此属性用于配置 [AppBar]。

### iconTheme

{@macro material_ui.appbar.iconTheme}

此属性用于配置 [AppBar]。

### leading

{@macro material_ui.appbar.leading}

此属性用于配置 [AppBar]。

### leadingWidth

{@macro material_ui.appbar.leadingWidth}

此属性用于配置 [AppBar]。

### onStretchTrigger

当用户过度滚动（over-scroll）到 [stretchTriggerOffset] 指定的偏移量时执行的回调函数。

### pinned

应用栏是否应在滚动视图起始位置保持可见。

应用栏仍可以随用户滚动而展开或收缩，但它会一直保持可见，而不会被滚出视图。

## 动画示例

以下动画展示了应用栏在此属性不同取值下的滚动行为变化。

- [pinned] 设为 false 的应用栏：
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar.mp4}
- [pinned] 设为 true 的应用栏：
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar_pinned.mp4}

另请参阅：

- [SliverAppBar]：查看此属性与 [floating] 结合时更改应用栏行为的更多动画示例。

### primary

{@macro material_ui.appbar.primary}

此属性用于配置 [AppBar]。

### scrolledUnderElevation

{@macro material_ui.appbar.scrolledUnderElevation}

此属性用于配置 [AppBar]。

### shadowColor

{@macro material_ui.appbar.shadowColor}

此属性用于配置 [AppBar]。

### shape

{@macro material_ui.appbar.shape}

此属性用于配置 [AppBar]。

### snap

如果 [snap] 和 [floating] 均为 true，浮动应用栏会"吸附"（snap）进入视图。

如果 [snap] 为 true，暴露浮动应用栏的滚动会触发一个将整个应用栏滑入视图的动画。类似地，如果滚动导致应用栏消失，该动画会将应用栏完全滑出视图。此外，将 [snap] 设为 true 后，当框架通过调用 [RenderObject.showOnScreen] 尝试展示应用栏内容时，会使浮动应用栏完全展开。例如，当浮动应用栏中的 [TextField] 获得焦点时，如果 [snap] 为 true，框架会始终完全展开浮动应用栏，以展示获得焦点的 [TextField]。

吸附效果仅在应用栏处于浮动状态时生效，应用栏出现在滚动视图顶部时不适用。

## 动画示例

以下动画展示了应用栏在此属性不同取值下的滚动行为变化。

- [snap] 设为 false 的应用栏：
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar_floating.mp4}
- [snap] 设为 true 的应用栏：
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar_floating_snap.mp4}

另请参阅：

- [SliverAppBar]：查看此属性与 [pinned]、[floating] 结合时更改应用栏行为的更多动画示例。

### stretch

应用栏是否应拉伸以填充过度滚动区域。

应用栏仍可以随用户滚动而展开或收缩，但当用户过度滚动时它也会拉伸。

### stretchTriggerOffset

触发 [onStretchTrigger] 所需的过度滚动偏移量。

默认为 100.0。

### surfaceTintColor

{@macro material_ui.appbar.surfaceTintColor}

此属性用于配置 [AppBar]。

### systemOverlayStyle

{@macro material_ui.appbar.systemOverlayStyle}

此属性用于配置 [AppBar]。

### title

{@macro material_ui.appbar.title}

此属性用于配置 [AppBar]。

### titleSpacing

{@macro material_ui.appbar.titleSpacing}

此属性用于配置 [AppBar]。

### titleTextStyle

{@macro material_ui.appbar.titleTextStyle}

此属性用于配置 [AppBar]。

### toolbarHeight

{@macro material_ui.appbar.toolbarHeight}

此属性用于配置 [AppBar]。

### toolbarTextStyle

{@macro material_ui.appbar.toolbarTextStyle}

此属性用于配置 [AppBar]。

### useDefaultSemanticsOrder

{@macro material_ui.appbar.useDefaultSemanticsOrder}

此属性用于配置 [AppBar]。
</content>
