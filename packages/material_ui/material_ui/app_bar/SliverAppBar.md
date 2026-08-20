---
title: SliverAppBar
slug: SliverAppBar-class
---

A Material Design app bar that integrates with a [CustomScrollView].

An app bar consists of a toolbar and potentially other widgets, such as a [TabBar] and a [FlexibleSpaceBar]. App bars typically expose one or more common actions with [IconButton]s which are optionally followed by a [PopupMenuButton] for less common operations.

Learn more about [SliverAppBar] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=R9C5KMJKluE).

Sliver app bars are typically used as the first child of a [CustomScrollView], which lets the app bar integrate with the scroll view so that it can vary in height according to the scroll offset or float above the other content in the scroll view. For a fixed-height app bar at the top of the screen see [AppBar], which is used in the [Scaffold.appBar] slot.

The AppBar displays the toolbar widgets, [leading], [title], and [actions], above the [bottom] (if any). If a [flexibleSpace] widget is specified then it is stacked behind the toolbar and the bottom widget.

<callout-box>

This is an example that could be included in a [CustomScrollView]'s [CustomScrollView.slivers] list:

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

Here is an example of [SliverAppBar] when using [stretch] and [onStretchTrigger].

{@macro material_ui.dartpad_guide}

{@example /example/lib/app_bar/sliver_app_bar.4.dart#body}

</callout-box>

<callout-box>

This sample shows a [SliverAppBar] and its behavior when using the [pinned], [snap] and [floating] parameters.

{@macro material_ui.dartpad_guide}

{@example /example/lib/app_bar/sliver_app_bar.1.dart#body}

</callout-box>

## Animated Examples

The following animations show how app bars with different configurations behave when a user scrolls up and then down again.

- App bar with [floating]: false, [pinned]: false, [snap]: false:
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar.mp4}

- App bar with [floating]: true, [pinned]: false, [snap]: false:
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar_floating.mp4}

- App bar with [floating]: true, [pinned]: false, [snap]: true:
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar_floating_snap.mp4}

- App bar with [floating]: true, [pinned]: true, [snap]: false:
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar_pinned_floating.mp4}

- App bar with [floating]: true, [pinned]: true, [snap]: true:
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar_pinned_floating_snap.mp4}

- App bar with [floating]: false, [pinned]: true, [snap]: false:
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar_pinned.mp4}

The property [snap] can only be set to true if [floating] is also true.

See also:

- [CustomScrollView], which integrates the [SliverAppBar] into its scrolling.
- [AppBar], which is a fixed-height app bar for use in [Scaffold.appBar].
- [TabBar], which is typically placed in the [bottom] slot of the [AppBar] if the screen has multiple pages arranged in tabs.
- [IconButton], which is used with [actions] to show buttons on the app bar.
- [PopupMenuButton], to show a popup menu on the app bar, via [actions].
- [FlexibleSpaceBar], which is used with [flexibleSpace] when the app bar can expand and collapse.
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

Creates a Material Design app bar that can be placed in a [CustomScrollView].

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

Creates a Material Design large top app bar that can be placed in a [CustomScrollView].

Returns a [SliverAppBar] configured with appropriate defaults for a large top app bar as defined in Material 3. It starts fully expanded with the title in an area underneath the main row of icons. When the [CustomScrollView] is scrolled, the title will be scrolled under the main row. When it is fully collapsed, a smaller version of the title will fade in on the main row. The reverse will happen if it is expanded again.

<callout-box>

This sample shows how to use [SliverAppBar.large] in a [CustomScrollView].

{@macro material_ui.dartpad_guide}

{@example /example/lib/app_bar/sliver_app_bar.3.dart#body}

</callout-box>

See also:

- [AppBar], for a small or center-aligned top app bar.
- [SliverAppBar.medium], for a medium top app bar.
- https://m3.material.io/components/top-app-bar/overview, the Material 3 app bar specification.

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

Creates a Material Design medium top app bar that can be placed in a [CustomScrollView].

Returns a [SliverAppBar] configured with appropriate defaults for a medium top app bar as defined in Material 3. It starts fully expanded with the title in an area underneath the main row of icons. When the [CustomScrollView] is scrolled, the title will be scrolled under the main row. When it is fully collapsed, a smaller version of the title will fade in on the main row. The reverse will happen if it is expanded again.

<callout-box>

This sample shows how to use [SliverAppBar.medium] in a [CustomScrollView].

{@macro material_ui.dartpad_guide}

{@example /example/lib/app_bar/sliver_app_bar.2.dart#body}

</callout-box>

See also:

- [AppBar], for a small or center-aligned top app bar.
- [SliverAppBar.large], for a large top app bar.
- https://m3.material.io/components/top-app-bar/overview, the Material 3 app bar specification.

## 实例属性

### actions

{@macro material_ui.appbar.actions}

This property is used to configure an [AppBar].

### actionsIconTheme

{@macro material_ui.appbar.actionsIconTheme}

This property is used to configure an [AppBar].

### actionsPadding

{@macro material_ui.appbar.actionsPadding}

This property is used to configure an [AppBar].

### automaticallyImplyActions

{@macro material_ui.appbar.automaticallyImplyActions}

This property is used to configure an [AppBar].

### automaticallyImplyLeading

{@macro material_ui.appbar.automaticallyImplyLeading}

This property is used to configure an [AppBar].

### backgroundColor

{@macro material_ui.appbar.backgroundColor}

This property is used to configure an [AppBar].

### bottom

{@macro material_ui.appbar.bottom}

This property is used to configure an [AppBar].

### centerTitle

{@macro material_ui.appbar.centerTitle}

This property is used to configure an [AppBar].

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

### collapsedHeight

Defines the height of the app bar when it is collapsed.

By default, the collapsed height is [toolbarHeight]. If [bottom] widget is specified, then its height from [PreferredSizeWidget.preferredSize] is added to the height. If [primary] is true, then the [MediaQuery] top padding, [EdgeInsets.top] of [MediaQueryData.padding], is added as well.

If [pinned] and [floating] are true, with [bottom] set, the default collapsed height is only the height of [PreferredSizeWidget.preferredSize] with the [MediaQuery] top padding.

### elevation

{@macro material_ui.appbar.elevation}

This property is used to configure an [AppBar].

### excludeHeaderSemantics

{@macro material_ui.appbar.excludeHeaderSemantics}

This property is used to configure an [AppBar].

### expandedHeight

The size of the app bar when it is fully expanded.

By default, the total height of the toolbar and the bottom widget (if any). If a [flexibleSpace] widget is specified this height should be big enough to accommodate whatever that widget contains.

This does not include the status bar height (which will be automatically included if [primary] is true).

### flexibleSpace

{@macro material_ui.appbar.flexibleSpace}

This property is used to configure an [AppBar].

### floating

Whether the app bar should become visible as soon as the user scrolls towards the app bar.

Otherwise, the user will need to scroll near the top of the scroll view to reveal the app bar.

If [snap] is true then a scroll that exposes the app bar will trigger an animation that slides the entire app bar into view. Similarly if a scroll dismisses the app bar, the animation will slide it completely out of view.

## Animated Examples

The following animations show how the app bar changes its scrolling behavior based on the value of this property.

- App bar with [floating] set to false:
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar.mp4}
- App bar with [floating] set to true:
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar_floating.mp4}

See also:

- [SliverAppBar] for more animated examples of how this property changes the behavior of the app bar in combination with [pinned] and [snap].

### forceElevated

Whether to show the shadow appropriate for the [elevation] even if the content is not scrolled under the [AppBar].

Defaults to false, meaning that the [elevation] is only applied when the [AppBar] is being displayed over content that is scrolled under it.

When set to true, the [elevation] is applied regardless.

Ignored when [elevation] is zero.

### forceMaterialTransparency

{@macro material_ui.appbar.forceMaterialTransparency}

This property is used to configure an [AppBar].

### foregroundColor

{@macro material_ui.appbar.foregroundColor}

This property is used to configure an [AppBar].

### iconTheme

{@macro material_ui.appbar.iconTheme}

This property is used to configure an [AppBar].

### leading

{@macro material_ui.appbar.leading}

This property is used to configure an [AppBar].

### leadingWidth

{@macro material_ui.appbar.leadingWidth}

This property is used to configure an [AppBar].

### onStretchTrigger

The callback function to be executed when a user over-scrolls to the offset specified by [stretchTriggerOffset].

### pinned

Whether the app bar should remain visible at the start of the scroll view.

The app bar can still expand and contract as the user scrolls, but it will remain visible rather than being scrolled out of view.

## Animated Examples

The following animations show how the app bar changes its scrolling behavior based on the value of this property.

- App bar with [pinned] set to false:
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar.mp4}
- App bar with [pinned] set to true:
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar_pinned.mp4}

See also:

- [SliverAppBar] for more animated examples of how this property changes the behavior of the app bar in combination with [floating].

### primary

{@macro material_ui.appbar.primary}

This property is used to configure an [AppBar].

### scrolledUnderElevation

{@macro material_ui.appbar.scrolledUnderElevation}

This property is used to configure an [AppBar].

### shadowColor

{@macro material_ui.appbar.shadowColor}

This property is used to configure an [AppBar].

### shape

{@macro material_ui.appbar.shape}

This property is used to configure an [AppBar].

### snap

If [snap] and [floating] are true then the floating app bar will "snap" into view.

If [snap] is true then a scroll that exposes the floating app bar will trigger an animation that slides the entire app bar into view. Similarly if a scroll dismisses the app bar, the animation will slide the app bar completely out of view. Additionally, setting [snap] to true will fully expand the floating app bar when the framework tries to reveal the contents of the app bar by calling [RenderObject.showOnScreen]. For example, when a [TextField] in the floating app bar gains focus, if [snap] is true, the framework will always fully expand the floating app bar, in order to reveal the focused [TextField].

Snapping only applies when the app bar is floating, not when the app bar appears at the top of its scroll view.

## Animated Examples

The following animations show how the app bar changes its scrolling behavior based on the value of this property.

- App bar with [snap] set to false:
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar_floating.mp4}
- App bar with [snap] set to true:
  {@animation 476 400 https://flutter.github.io/assets-for-api-docs/assets/material/app_bar_floating_snap.mp4}

See also:

- [SliverAppBar] for more animated examples of how this property changes the behavior of the app bar in combination with [pinned] and [floating].

### stretch

Whether the app bar should stretch to fill the over-scroll area.

The app bar can still expand and contract as the user scrolls, but it will also stretch when the user over-scrolls.

### stretchTriggerOffset

The offset of overscroll required to activate [onStretchTrigger].

This defaults to 100.0.

### surfaceTintColor

{@macro material_ui.appbar.surfaceTintColor}

This property is used to configure an [AppBar].

### systemOverlayStyle

{@macro material_ui.appbar.systemOverlayStyle}

This property is used to configure an [AppBar].

### title

{@macro material_ui.appbar.title}

This property is used to configure an [AppBar].

### titleSpacing

{@macro material_ui.appbar.titleSpacing}

This property is used to configure an [AppBar].

### titleTextStyle

{@macro material_ui.appbar.titleTextStyle}

This property is used to configure an [AppBar].

### toolbarHeight

{@macro material_ui.appbar.toolbarHeight}

This property is used to configure an [AppBar].

### toolbarTextStyle

{@macro material_ui.appbar.toolbarTextStyle}

This property is used to configure an [AppBar].

### useDefaultSemanticsOrder

{@macro material_ui.appbar.useDefaultSemanticsOrder}

This property is used to configure an [AppBar].
