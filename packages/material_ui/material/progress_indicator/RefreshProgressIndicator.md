---
title: RefreshProgressIndicator
slug: RefreshProgressIndicator-class
---

An indicator for the progress of refreshing the contents of a widget.

Typically used for swipe-to-refresh interactions. See [RefreshIndicator] for a complete implementation of swipe-to-refresh driven by a [Scrollable] widget.

The indicator arc is displayed with [valueColor], an animated value. To specify a constant color use: `AlwaysStoppedAnimation<Color>(color)`.

See also:

- [RefreshIndicator], which automatically displays a [CircularProgressIndicator] when the underlying vertical scrollable is overscrolled.

## 构造函数

### new

```dart
const RefreshProgressIndicator({
  Key? key,
  double? value,
  Color? backgroundColor,
  Color? color,
  Animation<Color?>? valueColor,
  double? strokeWidth = defaultStrokeWidth,
  double? strokeAlign,
  String? semanticsLabel,
  String? semanticsValue,
  StrokeCap? strokeCap,
  double elevation = 2.0,
  EdgeInsetsGeometry indicatorMargin = const EdgeInsets.all(4.0),
  EdgeInsetsGeometry indicatorPadding = const EdgeInsets.all(12.0),
})
```

Creates a refresh progress indicator.

Rather than creating a refresh progress indicator directly, consider using a [RefreshIndicator] together with a [Scrollable] widget.

{@macro flutter.material.ProgressIndicator.ProgressIndicator}

## 静态属性

### defaultStrokeWidth

Default stroke width.

## 实例属性

### backgroundColor

override
no setter
{@template flutter.material.RefreshProgressIndicator.backgroundColor}
Background color of that fills the circle under the refresh indicator.

If [RefreshIndicator.backgroundColor] is null then the ambient [ProgressIndicatorThemeData.refreshBackgroundColor] will be used. If that is null, then the ambient theme's [ThemeData.canvasColor] will be used.
{@endtemplate}

### elevation

{@macro flutter.material.material.elevation}

### indicatorMargin

The amount of space by which to inset the whole indicator. It accommodates the [elevation] of the indicator.

### indicatorPadding

The amount of space by which to inset the inner refresh indicator.
