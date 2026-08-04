---
title: AnimatedPhysicalModel
slug: AnimatedPhysicalModel-class
---

Animated version of [PhysicalModel].

The [borderRadius] and [elevation] are animated.

The [color] is animated if the [animateColor] property is set; otherwise, the color changes immediately at the start of the animation for the other two properties. This allows the color to be animated independently (e.g. because it is being driven by an [AnimatedTheme]).

The [shape] is not animated.

Here's an illustration of what using this widget looks like, using a [curve] of [Curves.fastOutSlowIn].
{@animation 250 266 https://flutter.github.io/assets-for-api-docs/assets/widgets/animated_physical_model.mp4}

## 构造函数

### new

```dart
const AnimatedPhysicalModel({
  Key? key,
  required Widget child,
  BoxShape shape = BoxShape.rectangle,
  Clip clipBehavior = Clip.none,
  BorderRadius? borderRadius,
  double elevation = 0.0,
  required Color color,
  bool animateColor = true,
  required Color shadowColor,
  bool animateShadowColor = true,
  Curve curve,
  required Duration duration,
  VoidCallback? onEnd,
})
```

Creates a widget that animates the properties of a [PhysicalModel].

The [elevation] must be non-negative.

Animating [color] is optional and is controlled by the [animateColor] flag.

Animating [shadowColor] is optional and is controlled by the [animateShadowColor] flag.

## 实例属性

### animateColor
Whether the color should be animated.

### animateShadowColor
Whether the shadow color should be animated.

### borderRadius
The target border radius of the rounded corners for a rectangle shape.

If null, treated as [BorderRadius.zero].

### child
The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}

### clipBehavior
{@macro flutter.material.Material.clipBehavior}

Defaults to [Clip.none].

### color
The target background color.

### elevation
The target z-coordinate relative to the parent at which to place this physical object.

The value will always be non-negative.

### shadowColor
The target shadow color.

### shape
The type of shape.

This property is not animated.

