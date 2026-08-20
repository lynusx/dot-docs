---
title: NavigationIndicator
slug: NavigationIndicator-class
---

Selection Indicator for the Material 3 [NavigationBar] and [NavigationRail] components.

When [animation] is 0, the indicator is not present. As [animation] grows from 0 to 1, the indicator scales in on the x axis.

Used in a [Stack] widget behind the icons in the Material 3 Navigation Bar to illuminate the selected destination.

## 构造函数

### new

```dart
const NavigationIndicator({
  super.key,
  required Animation<double> animation,
  Color? color,
  double width = _kIndicatorWidth,
  double height = _kIndicatorHeight,
  BorderRadius borderRadius = const BorderRadius.all(Radius.circular(16)),
  ShapeBorder? shape,
})
```

Builds an indicator, usually used in a stack behind the icon of a navigation bar destination.

## 实例属性

### animation

Determines the scale of the indicator.

When [animation] is 0, the indicator is not present. The indicator scales in as [animation] grows from 0 to 1.

### borderRadius

The border radius of the shape of the indicator.

This is used to create a [RoundedRectangleBorder] shape for the indicator. This is ignored if [shape] is non-null.

Defaults to `BorderRadius.circular(16)`.

### color

The fill color of this indicator.

If null, defaults to [ColorScheme.secondary].

### height

The height of this indicator.

Defaults to `32`.

### shape

The shape of the indicator.

If non-null this is used as the shape used to draw the background of the indicator. If null then a [RoundedRectangleBorder] with the [borderRadius] is used.

### width

The width of this indicator.

Defaults to `64`.
