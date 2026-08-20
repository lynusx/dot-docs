---
title: FlexibleSpaceBar
slug: FlexibleSpaceBar-class
---

The part of a Material Design [AppBar] that expands, collapses, and stretches.

Learn more about [FlexibleSpaceBar] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=mSc7qFzxHDw).

Most commonly used in the [SliverAppBar.flexibleSpace] field, a flexible space bar expands and contracts as the app scrolls so that the [AppBar] reaches from the top of the app to the top of the scrolling contents of the app. When using [SliverAppBar.flexibleSpace], the [SliverAppBar.expandedHeight] must be large enough to accommodate the [SliverAppBar.flexibleSpace] widget.

Furthermore is included functionality for stretch behavior. When [SliverAppBar.stretch] is true, and your [ScrollPhysics] allow for overscroll, this space will stretch with the overscroll.

The widget that sizes the [AppBar] must wrap it in the widget returned by [FlexibleSpaceBar.createSettings], to convey sizing information down to the [FlexibleSpaceBar].

<callout-box>

This sample application demonstrates the different features of the [FlexibleSpaceBar] when used in a [SliverAppBar]. This app bar is configured to stretch into the overscroll space, and uses the [FlexibleSpaceBar.stretchModes] to apply `fadeTitle`, `blurBackground` and `zoomBackground`. The app bar also makes use of [CollapseMode.parallax] by default.

{@macro material_ui.dartpad_guide}

{@example /example/lib/flexible_space_bar/flexible_space_bar.0.dart#body}

</callout-box>

See also:

- [SliverAppBar], which implements the expanding and contracting.
- [AppBar], which is used by [SliverAppBar].
- <https://material.io/design/components/app-bars-top.html#behavior>

## 构造函数

### new

```dart
const FlexibleSpaceBar({
  super.key,
  Widget? title,
  Widget? background,
  bool? centerTitle,
  EdgeInsetsGeometry? titlePadding,
  CollapseMode collapseMode = CollapseMode.parallax,
  List<StretchMode> stretchModes = const <StretchMode>[
    StretchMode.zoomBackground,
  ],
  double expandedTitleScale = 1.5,
})
```

Creates a flexible space bar.

Most commonly used in the [AppBar.flexibleSpace] field.

## 静态方法

### createSettings

```dart
Widget createSettings({
  double? toolbarOpacity,
  double? minExtent,
  double? maxExtent,
  bool? isScrolledUnder,
  bool? hasLeading,
  required double currentExtent,
  required Widget child,
})
```

Wraps a widget that contains an [AppBar] to convey sizing information down to the [FlexibleSpaceBar].

Used by [Scaffold] and [SliverAppBar].

`toolbarOpacity` affects how transparent the text within the toolbar appears. `minExtent` sets the minimum height of the resulting [FlexibleSpaceBar] when fully collapsed. `maxExtent` sets the maximum height of the resulting [FlexibleSpaceBar] when fully expanded. `currentExtent` sets the scale of the [FlexibleSpaceBar.background] and [FlexibleSpaceBar.title] widgets of [FlexibleSpaceBar] upon initialization. `scrolledUnder` is true if the [FlexibleSpaceBar] overlaps the app's primary scrollable, false if it does not, and null if the caller has not determined as much. See also:

- [FlexibleSpaceBarSettings] which creates a settings object that can be used to specify these settings to a [FlexibleSpaceBar].

## 实例属性

### background

Shown behind the [title] when expanded.

Typically an [Image] widget with [Image.fit] set to [BoxFit.cover].

### centerTitle

Whether the title should be centered.

If the length of the title is greater than the available space, set this property to false. This aligns the title to the start of the flexible space bar and applies [titlePadding] to the title.

By default this property is true if the current target platform is [TargetPlatform.iOS] or [TargetPlatform.macOS], false otherwise.

### collapseMode

Collapse effect while scrolling.

Defaults to [CollapseMode.parallax].

### expandedTitleScale

Defines how much the title is scaled when the FlexibleSpaceBar is expanded due to the user scrolling downwards. The title is scaled uniformly on the x and y axes while maintaining its bottom-left position (bottom-center if [centerTitle] is true).

Defaults to 1.5 and must be greater than 1.

### stretchModes

Stretch effect while over-scrolling.

Defaults to include [StretchMode.zoomBackground].

### title

The primary contents of the flexible space bar when expanded.

Typically a [Text] widget.

### titlePadding

Defines how far the [title] is inset from either the widget's bottom-left or its center.

Typically this property is used to adjust how far the title is inset from the bottom-left and it is specified along with [centerTitle] false.

If [centerTitle] is true, then the title is centered within the flexible space bar with a bottom padding of 16.0 pixels.

If [centerTitle] is false and [FlexibleSpaceBarSettings.hasLeading] is true, then the title is aligned to the start of the flexible space bar with the [titlePadding] applied. If [titlePadding] is null, then defaults to start padding of 72.0 pixels and bottom padding of 16.0 pixels.
