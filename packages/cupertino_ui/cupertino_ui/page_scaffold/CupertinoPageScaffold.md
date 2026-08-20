---
title: CupertinoPageScaffold
slug: CupertinoPageScaffold-class
---

Implements a single iOS application page's layout.

The scaffold lays out the navigation bar on top and the content between or behind the navigation bar.

When tapping a status bar at the top of the CupertinoPageScaffold, an animation will complete for the current primary [ScrollView], scrolling to the beginning. This is done using the [PrimaryScrollController] that encloses the [ScrollView]. The [ScrollView.primary] flag is used to connect a [ScrollView] to the enclosing [PrimaryScrollController].

<callout-box>

This example shows a [CupertinoPageScaffold] with a [Center] as a [child]. The [CupertinoButton] is connected to a callback that increments a counter. The [backgroundColor] can be changed.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/page_scaffold/cupertino_page_scaffold.0.dart#body}

</callout-box>

See also:

- [CupertinoTabScaffold], a similar widget for tabbed applications.
- [CupertinoPageRoute], a modal page route that typically hosts a [CupertinoPageScaffold] with support for iOS-style page transitions.

## 构造函数

### new

```dart
const CupertinoPageScaffold({
  super.key,
  ObstructingPreferredSizeWidget? navigationBar,
  Color? backgroundColor,
  bool resizeToAvoidBottomInset = true,
  required Widget child,
})
```

Creates a layout for pages with a navigation bar at the top.

## 实例属性

### backgroundColor

The color of the widget that underlies the entire scaffold.

By default uses [CupertinoTheme]'s `scaffoldBackgroundColor` when null.

### child

Widget to show in the main content area.

Content can slide under the [navigationBar] when they're translucent. In that case, the child's [BuildContext]'s [MediaQuery] will have a top padding indicating the area of obstructing overlap from the [navigationBar].

### navigationBar

The [navigationBar], typically a [CupertinoNavigationBar], is drawn at the top of the screen.

If translucent, the main content may slide behind it. Otherwise, the main content's top margin will be offset by its height.

The scaffold assumes the navigation bar will account for the [MediaQuery] top padding, also consume it if the navigation bar is opaque.

By default [navigationBar] disables text scaling to match the native iOS behavior. To override such behavior, wrap each of the [navigationBar]'s components inside a [MediaQuery] with the desired [TextScaler].

### resizeToAvoidBottomInset

Whether the [child] should size itself to avoid the window's bottom inset.

For example, if there is an onscreen keyboard displayed above the scaffold, the body can be resized to avoid overlapping the keyboard, which prevents widgets inside the body from being obscured by the keyboard.

Defaults to true.
