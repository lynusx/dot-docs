---
title: AnimatedTheme
slug: AnimatedTheme-class
---

Animated version of [Theme] which automatically transitions the colors, etc, over a given duration whenever the given theme changes.

Here's an illustration of what using this widget looks like, using a [curve] of [Curves.elasticInOut].
{@animation 250 266 https://flutter.github.io/assets-for-api-docs/assets/widgets/animated_theme.mp4}

See also:

- [Theme], which [AnimatedTheme] uses to actually apply the interpolated theme.
- [ThemeData], which describes the actual configuration of a theme.
- [MaterialApp], which includes an [AnimatedTheme] widget configured via the [MaterialApp.theme] argument.

## 构造函数

### new

```dart
const AnimatedTheme({
  Key? key,
  required ThemeData data,
  Curve curve,
  Duration duration = kThemeAnimationDuration,
  VoidCallback? onEnd,
  required Widget child,
})
```

Creates an animated theme.

By default, the theme transition uses a linear curve.

## 实例属性

### child

The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}

### data

Specifies the color and typography values for descendant widgets.
