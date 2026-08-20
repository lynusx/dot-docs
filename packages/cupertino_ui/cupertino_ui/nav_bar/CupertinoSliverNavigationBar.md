---
title: CupertinoSliverNavigationBar
slug: CupertinoSliverNavigationBar-class
---

An iOS-styled navigation bar with iOS-11-style large titles using slivers.

The [CupertinoSliverNavigationBar] must be placed in a sliver group such as the [CustomScrollView].

This navigation bar consists of two sections, a pinned static section on top and a sliding section containing iOS-11-style large title below it.

It should be placed at top of the screen and automatically accounts for the iOS status bar.

This navigation bar is expanded only in portrait orientation. In landscape mode, the navigation bar remains permanently collapsed. The navigation bar also collapses when scrolling in portrait mode.

Minimally, a [largeTitle] widget will appear in the middle of the app bar when the sliver is collapsed and transfer to the area below in larger font when the sliver is expanded. This expanded view will only trigger in portrait orientation, while in landscape mode the bar will stay in its collapsed view.

For advanced uses, an optional [middle] widget can be supplied to show a different widget in the middle of the navigation bar when the sliver is collapsed.

Like [CupertinoNavigationBar], it also supports a [leading] and [trailing] widget on the static section on top that remains while scrolling.

The [leading] widget will automatically be a back chevron icon button (or a cancel button in case of a fullscreen dialog) to pop the current route if none is provided and [automaticallyImplyLeading] is true (true by default).

The [largeTitle] widget will automatically be a title text from the current [CupertinoPageRoute] if none is provided and [automaticallyImplyTitle] is true (true by default).

When [transitionBetweenRoutes] is true, this navigation bar will transition on top of the routes instead of inside them if the route being transitioned to also has a [CupertinoNavigationBar] or a [CupertinoSliverNavigationBar] with [transitionBetweenRoutes] set to true. If [transitionBetweenRoutes] is true, none of the [Widget] parameters can contain any [GlobalKey]s in their subtrees since those widgets will exist in multiple places in the tree simultaneously.

By default, only one [CupertinoNavigationBar] or [CupertinoSliverNavigationBar] should be present in each [PageRoute] to support the default transitions. Use [transitionBetweenRoutes] or [heroTag] to customize the transition behavior for multiple navigation bars per route.

The [stretch] parameter determines whether the nav bar should stretch to fill the over-scroll area. The nav bar can still expand and contract as the user scrolls, but it will also stretch when the user over-scrolls if the [stretch] value is `true`. Defaults to `false`.

<callout-box>

This example shows [CupertinoSliverNavigationBar] in action inside a [CustomScrollView].

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/nav_bar/cupertino_sliver_nav_bar.0.dart#body}

</callout-box>

<callout-box>

To add a widget to the bottom of the nav bar, wrap it with [PreferredSize] and provide its fully extended size.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/nav_bar/cupertino_sliver_nav_bar.2.dart#body}

</callout-box>

See also:

- [CupertinoNavigationBar], an iOS navigation bar for use on non-scrolling pages.
- [CustomScrollView], a ScrollView that creates custom scroll effects using slivers.
- <https://developer.apple.com/design/human-interface-guidelines/ios/bars/navigation-bars/>

## 构造函数

### new

```dart
const CupertinoSliverNavigationBar({
  super.key,
  Widget? largeTitle,
  Widget? leading,
  bool automaticallyImplyLeading = true,
  bool automaticallyImplyTitle = true,
  bool alwaysShowMiddle = true,
  String? previousPageTitle,
  Widget? middle,
  Widget? trailing,
  Border? border = _kDefaultNavBarBorder,
  Color? backgroundColor,
  bool automaticBackgroundVisibility = true,
  bool enableBackgroundFilterBlur = true,
  Brightness? brightness,
  EdgeInsetsDirectional? padding,
  bool transitionBetweenRoutes = true,
  Object heroTag = _defaultHeroTag,
  bool stretch = false,
  PreferredSizeWidget? bottom,
  NavigationBarBottomMode? bottomMode,
})
```

Creates a navigation bar for scrolling lists.

If [automaticallyImplyTitle] is false, then the [largeTitle] argument is required.

### search

```dart
const CupertinoSliverNavigationBar.search({
  super.key,
  required Widget? searchField,
  Widget? largeTitle,
  Widget? leading,
  bool automaticallyImplyLeading = true,
  bool automaticallyImplyTitle = true,
  bool alwaysShowMiddle = true,
  String? previousPageTitle,
  Widget? middle,
  Widget? trailing,
  Border? border = _kDefaultNavBarBorder,
  Color? backgroundColor,
  bool automaticBackgroundVisibility = true,
  bool enableBackgroundFilterBlur = true,
  Brightness? brightness,
  EdgeInsetsDirectional? padding,
  bool transitionBetweenRoutes = true,
  Object heroTag = _defaultHeroTag,
  bool stretch = false,
  NavigationBarBottomMode? bottomMode = NavigationBarBottomMode.automatic,
  ValueChanged<bool>? onSearchableBottomTap,
})
```

A navigation bar for scrolling lists that integrates a provided search field directly into the navigation bar.

This search-enabled navigation bar is functionally equivalent to the standard [CupertinoSliverNavigationBar] constructor, but with the addition of [searchField], which sits at the bottom of the navigation bar.

When the search field is tapped, [leading], [trailing], [middle], and [largeTitle] all collapse, causing the search field to animate to the 'top' of the navigation bar. A 'Cancel' button is presented next to the active [searchField], which when tapped, closes the search view, bringing the navigation bar back to its initial state.

If [automaticallyImplyTitle] is false, then the [largeTitle] argument is required.

<callout-box>

This example demonstrates how to use a [CupertinoSliverNavigationBar.search] to manage a search view.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/nav_bar/cupertino_sliver_nav_bar.1.dart#body}

</callout-box>

## 实例属性

### alwaysShowMiddle

Controls whether [middle] widget should always be visible (even in expanded state).

If true (default) and [middle] is not null, [middle] widget is always visible. If false, [middle] widget is visible only in collapsed state if it is provided.

This should be set to false if you only want to show [largeTitle] in expanded state and [middle] in collapsed state.

### automaticBackgroundVisibility

{@macro cupertino_ui.CupertinoNavigationBar.automaticBackgroundVisibility}

### automaticallyImplyLeading

{@macro cupertino_ui.CupertinoNavigationBar.automaticallyImplyLeading}

### automaticallyImplyTitle

Controls whether we should try to imply the [largeTitle] widget if null.

If true and [largeTitle] is null, automatically fill in a [Text] widget with the current route's `title` if the route is a [CupertinoPageRoute]. If [largeTitle] widget is not null, this parameter has no effect.

### backgroundColor

{@macro cupertino_ui.CupertinoNavigationBar.backgroundColor}

### border

{@macro cupertino_ui.CupertinoNavigationBar.border}

### bottom

A widget to place at the bottom of the large title or static navigation bar if there is no large title.

Only widgets that implement [PreferredSizeWidget] can be used at the bottom of a navigation bar.

See also:

- [PreferredSize], which can be used to give an arbitrary widget a preferred size.

### bottomMode

Modes that determine how to display the navigation bar's [bottom], or the search field in a [CupertinoSliverNavigationBar.search].

If null, defaults to [NavigationBarBottomMode.automatic] if either a [bottom] is provided or this is a [CupertinoSliverNavigationBar.search].

### brightness

{@macro cupertino_ui.CupertinoNavigationBar.brightness}

### enableBackgroundFilterBlur

{@macro cupertino_ui.CupertinoNavigationBar.enableBackgroundFilterBlur}

### heroTag

{@macro cupertino_ui.CupertinoNavigationBar.heroTag}

### largeTitle

The navigation bar's title.

This text will appear in the top static navigation bar when collapsed and below the navigation bar, in a larger font, when expanded.

A suitable [DefaultTextStyle] is provided around this widget as it is moved around, to change its font size.

If [middle] is null, then the [largeTitle] widget will be inserted into the tree in two places when transitioning from the collapsed state to the expanded state. It is therefore imperative that this subtree not contain any [GlobalKey]s, and that it not rely on maintaining state (for example, animations will not survive the transition from one location to the other, and may in fact be visible in two places at once during the transition).

If null and [automaticallyImplyTitle] is true, an appropriate [Text] title will be created if the current route is a [CupertinoPageRoute] and has a `title`.

This parameter must either be non-null or the route must have a title ([CupertinoPageRoute.title]) and [automaticallyImplyTitle] must be true.

### leading

{@macro cupertino_ui.CupertinoNavigationBar.leading}

This widget is visible in both collapsed and expanded states.

### middle

A widget to place in the middle of the static navigation bar instead of the [largeTitle].

If [alwaysShowMiddle] is true, this widget is visible in both the collapsed and expanded states of the navigation bar. Else, it is visible only in the collapsed state.

If null, [largeTitle] will be displayed in the navigation bar's collapsed state.

### onSearchableBottomTap

Called when the search field in [CupertinoSliverNavigationBar.search] is tapped, toggling between an active and an inactive search state.

### opaque

no setter
True if the navigation bar's background color has no transparency.

### padding

{@macro cupertino_ui.CupertinoNavigationBar.padding}

### previousPageTitle

{@macro cupertino_ui.CupertinoNavigationBar.previousPageTitle}

### searchField

The search field used in [CupertinoSliverNavigationBar.search].

The provided search field is constrained to a fixed height of 35 pixels in its inactive state, and [kMinInteractiveDimensionCupertino] pixels in its active state.

Typically a [CupertinoSearchTextField].

### stretch

Whether the nav bar should stretch to fill the over-scroll area.

The nav bar can still expand and contract as the user scrolls, but it will also stretch when the user over-scrolls if the [stretch] value is `true`.

When set to `true`, the nav bar will prevent subsequent slivers from accessing overscrolls. This may be undesirable for using overscroll-based widgets like the [CupertinoSliverRefreshControl].

Defaults to `false`.

### trailing

{@macro cupertino_ui.CupertinoNavigationBar.trailing}

This widget is visible in both collapsed and expanded states.

### transitionBetweenRoutes

{@macro cupertino_ui.CupertinoNavigationBar.transitionBetweenRoutes}
