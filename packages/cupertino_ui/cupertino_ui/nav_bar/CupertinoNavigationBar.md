---
title: CupertinoNavigationBar
slug: CupertinoNavigationBar-class
---

An iOS-styled navigation bar.

The navigation bar is a toolbar that minimally consists of a widget, normally a page title.

It also supports [leading] and [trailing] widgets on either end of the toolbar, typically for actions and navigation.

The [leading] widget will automatically be a back chevron icon button (or a cancel button in case of a fullscreen dialog) to pop the current route if none is provided and [automaticallyImplyLeading] is true (true by default).

This toolbar should be placed at top of the screen where it will automatically account for the OS's status bar.

If the given [backgroundColor]'s opacity is not 1.0 (which is the case by default), it will produce a blurring effect to the content behind it.

### Layout options

While the [CupertinoSliverNavigationBar] can dynamically change size and layout in response to scrolling, this static version can reflect the same large (expanded) layout, or the small (collapsed) layout.

The default constructor will display the collapsed version of the [CupertinoSliverNavigationBar]. The [middle] widget will automatically be a title text from the current [CupertinoPageRoute] if none is provided and [automaticallyImplyMiddle] is true (true by default).

Using the [CupertinoNavigationBar.large] constructor will display the expanded version of [CupertinoSliverNavigationBar]. The [largeTitle] widget will automatically be a title text from the current [CupertinoPageRoute] if none is provided and `automaticallyImplyTitle` is true (true by default).

### Transitions

When [transitionBetweenRoutes] is true, this navigation bar will transition on top of the routes instead of inside them if the route being transitioned to also has a [CupertinoNavigationBar] or a [CupertinoSliverNavigationBar] with [transitionBetweenRoutes] set to true. If [transitionBetweenRoutes] is true, none of the [Widget] parameters can contain a key in its subtree since that widget will exist in multiple places in the tree simultaneously.

By default, only one [CupertinoNavigationBar] or [CupertinoSliverNavigationBar] should be present in each [PageRoute] to support the default transitions. Use [transitionBetweenRoutes] or [heroTag] to customize the transition behavior for multiple navigation bars per route.

When used in a [CupertinoPageScaffold], [CupertinoPageScaffold.navigationBar] disables text scaling to match the native iOS behavior. To override this behavior, wrap each of the `navigationBar`'s components inside a [MediaQuery] with the desired [TextScaler].

<callout-box>

This example shows a [CupertinoNavigationBar] placed in a [CupertinoPageScaffold]. Since [backgroundColor]'s opacity is not 1.0, there is a blur effect and content slides underneath.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/nav_bar/cupertino_navigation_bar.0.dart#body}

</callout-box>

<callout-box>

This example shows the resulting layout from [CupertinoNavigationBar.large] constructor, showing a large title similar to the expanded state of [CupertinoSliverNavigationBar].

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/nav_bar/cupertino_navigation_bar.2.dart#body}

</callout-box>

See also:

- [CupertinoPageScaffold], a page layout helper typically hosting the [CupertinoNavigationBar].
- [CupertinoSliverNavigationBar] for a navigation bar to be placed in a scrolling list and that supports iOS-11-style large titles.
- <https://developer.apple.com/design/human-interface-guidelines/ios/bars/navigation-bars/>

## 构造函数

### new

```dart
const CupertinoNavigationBar({
  super.key,
  Widget? leading,
  bool automaticallyImplyLeading = true,
  bool automaticallyImplyMiddle = true,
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
  PreferredSizeWidget? bottom,
})
```

Creates a static iOS style navigation bar, with a centered [middle] title.

Similar to the collapsed state of [CupertinoSliverNavigationBar], which can dynamically change size in response to scrolling.

See also:

- [CupertinoNavigationBar.large], which creates a static iOS style navigation bar with a [largeTitle], similar to the expanded state of [CupertinoSliverNavigationBar].

### large

```dart
const CupertinoNavigationBar.large({
  super.key,
  Widget? largeTitle,
  Widget? leading,
  bool automaticallyImplyLeading = true,
  bool automaticallyImplyTitle = true,
  String? previousPageTitle,
  Widget? trailing,
  Border? border = _kDefaultNavBarBorder,
  Color? backgroundColor,
  bool automaticBackgroundVisibility = true,
  bool enableBackgroundFilterBlur = true,
  Brightness? brightness,
  EdgeInsetsDirectional? padding,
  bool transitionBetweenRoutes = true,
  Object heroTag = _defaultHeroTag,
  PreferredSizeWidget? bottom,
})
```

Creates a static iOS style navigation bar, with a left aligned [largeTitle].

Similar to the expanded state of [CupertinoSliverNavigationBar], which can dynamically change size in response to scrolling.

See also:

- [CupertinoNavigationBar]'s base constructor, which creates a static iOS style navigation bar with [middle], similar to the collapsed state of [CupertinoSliverNavigationBar].

## 实例属性

### automaticBackgroundVisibility

{@template cupertino_ui.CupertinoNavigationBar.automaticBackgroundVisibility}
Whether the navigation bar appears transparent when no content is scrolled under.

If this is true, the navigation bar's background color will be transparent until the content scrolls under it. If false, the navigation bar will always use [backgroundColor] as its background color.

If the navigation bar is not a child of a [CupertinoPageScaffold], this has no effect.

This value defaults to true.
{@endtemplate}

### automaticallyImplyLeading

{@template cupertino_ui.CupertinoNavigationBar.automaticallyImplyLeading}
Controls whether we should try to imply the leading widget if null.

If true and [leading] is null, automatically try to deduce what the [leading] widget should be. If [leading] widget is not null, this parameter has no effect.

Specifically this navigation bar will:

1. Show a 'Cancel' button if the current route is a `fullscreenDialog`. 2. Show a back chevron with [previousPageTitle] if [previousPageTitle] is not null. 3. Show a back chevron with the previous route's `title` if the current route is a [CupertinoPageRoute] and the previous route is also a [CupertinoPageRoute].
   {@endtemplate}

### automaticallyImplyMiddle

Controls whether we should try to imply the middle widget if null.

If true and [middle] is null, automatically fill in a [Text] widget with the current route's `title` if the route is a [CupertinoPageRoute]. If [middle] widget is not null, this parameter has no effect.

### backgroundColor

{@template cupertino_ui.CupertinoNavigationBar.backgroundColor}
The background color of the navigation bar. If it contains transparency, the tab bar will automatically produce a blurring effect to the content behind it. This behavior can be disabled by setting [enableBackgroundFilterBlur] to false.

By default, the navigation bar's background is visible only when scrolled under. This behavior can be controlled with [automaticBackgroundVisibility].

Defaults to [CupertinoTheme]'s `barBackgroundColor` if null.
{@endtemplate}

### border

{@template cupertino_ui.CupertinoNavigationBar.border}
The border of the navigation bar. By default renders a single pixel bottom border side.

If a border is null, the navigation bar will not display a border.
{@endtemplate}

### bottom

A widget to place at the bottom of the navigation bar.

Only widgets that implement [PreferredSizeWidget] can be used at the bottom of a navigation bar.

<callout-box>

This example shows a [CupertinoSearchTextField] at the bottom of a [CupertinoNavigationBar].

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/nav_bar/cupertino_navigation_bar.1.dart#body}

</callout-box>

See also:

- [PreferredSize], which can be used to give an arbitrary widget a preferred size.

### brightness

{@template cupertino_ui.CupertinoNavigationBar.brightness}
The brightness of the specified [backgroundColor].

Setting this value changes the style of the system status bar. Typically used to increase the contrast ratio of the system status bar over [backgroundColor].

If set to null, the value of the property will be inferred from the relative luminance of [backgroundColor].
{@endtemplate}

### enableBackgroundFilterBlur

{@template cupertino_ui.CupertinoNavigationBar.enableBackgroundFilterBlur}
Whether to have a blur effect when a non-opaque background color is used.

When [enableBackgroundFilterBlur] is set to false, the blur effect will be disabled. The behaviour of [enableBackgroundFilterBlur] will only be respected when [automaticBackgroundVisibility] is false or until content scrolls under the navbar.

This value defaults to true.
{@endtemplate}

### heroTag

{@template cupertino_ui.CupertinoNavigationBar.heroTag}
Tag for the navigation bar's Hero widget if [transitionBetweenRoutes] is true.

Defaults to a common tag between all [CupertinoNavigationBar] and [CupertinoSliverNavigationBar] instances of the same [Navigator]. With the default tag, all navigation bars of the same navigator can transition between each other as long as there's only one navigation bar per route.

This [heroTag] can be overridden to manually handle having multiple navigation bars per route or to transition between multiple [Navigator]s.

To disable Hero transitions for this navigation bar, set [transitionBetweenRoutes] to false.
{@endtemplate}

### largeTitle

The navigation bar's title, when using [CupertinoNavigationBar.large].

If null and `automaticallyImplyTitle` is true, an appropriate [Text] title will be created if the current route is a [CupertinoPageRoute] and has a `title`.

This property is null for the base [CupertinoNavigationBar] constructor, which shows a collapsed navigation bar and uses [middle] for the title instead.

See also:

- [CupertinoSliverNavigationBar.largeTitle], a similar property in the expanded state of [CupertinoSliverNavigationBar], which can dynamically change size in response to scrolling.

### leading

{@template cupertino_ui.CupertinoNavigationBar.leading}
Widget to place at the start of the navigation bar. Normally a back button for a normal page or a cancel button for full page dialogs.

If null and [automaticallyImplyLeading] is true, an appropriate button will be automatically created.
{@endtemplate}

### middle

The navigation bar's default title.

If null and [automaticallyImplyMiddle] is true, an appropriate [Text] title will be created if the current route is a [CupertinoPageRoute] and has a `title`.

This property is null for the [CupertinoNavigationBar.large] constructor, which shows an expanded navigation bar and uses [largeTitle] instead.

See also:

- [CupertinoSliverNavigationBar.middle], a similar property in the collapsed state of [CupertinoSliverNavigationBar], which can dynamically change size in response to scrolling.

### padding

{@template cupertino_ui.CupertinoNavigationBar.padding}
Padding for the contents of the navigation bar.

If null, the navigation bar will adopt the following defaults:

- Vertically, contents will be sized to the same height as the navigation bar itself minus the status bar.
- Horizontally, padding will be 16 pixels according to iOS specifications unless the leading widget is an automatically inserted back button, in which case the padding will be 0.

Vertical padding won't change the height of the nav bar.
{@endtemplate}

### previousPageTitle

{@template cupertino_ui.CupertinoNavigationBar.previousPageTitle}
Manually specify the previous route's title when automatically implying the leading back button.

Overrides the text shown with the back chevron instead of automatically showing the previous [CupertinoPageRoute]'s `title` when [automaticallyImplyLeading] is true.

Has no effect when [leading] is not null or if [automaticallyImplyLeading] is false.
{@endtemplate}

### trailing

{@template cupertino_ui.CupertinoNavigationBar.trailing}
Widget to place at the end of the navigation bar. Normally additional actions taken on the page such as a search or edit function.
{@endtemplate}

### transitionBetweenRoutes

{@template cupertino_ui.CupertinoNavigationBar.transitionBetweenRoutes}
Whether to transition between navigation bars.

When [transitionBetweenRoutes] is true, this navigation bar will transition on top of the routes instead of inside it if the route being transitioned to also has a [CupertinoNavigationBar] or a [CupertinoSliverNavigationBar] with [transitionBetweenRoutes] set to true.

This transition will also occur on edge back swipe gestures like on iOS but only if the previous page below has `maintainState` set to true on the [PageRoute].

When set to true, only one navigation bar can be present per route unless [heroTag] is also set.

This value defaults to true.
{@endtemplate}

## 实例方法

### shouldFullyObstruct

```dart
bool shouldFullyObstruct(BuildContext context)
```

override
True if the navigation bar's background color has no transparency.
