---
title: InteractiveInkFeature
slug: InteractiveInkFeature-class
---

An ink feature that displays a [color] "splash" in response to a user gesture that can be confirmed or canceled.

Subclasses call [confirm] when an input gesture is recognized. For example a press event might trigger an ink feature that's confirmed when the corresponding up event is seen.

Subclasses call [cancel] when an input gesture is aborted before it is recognized. For example a press event might trigger an ink feature that's canceled when the pointer is dragged out of the reference box.

The [InkWell] and [InkResponse] widgets generate instances of this class.

## 构造函数

### new

```dart
InteractiveInkFeature({
  required MaterialInkController controller,
  required RenderBox referenceBox,
  required Color _color,
  ShapeBorder? _customBorder,
  VoidCallback? onRemoved,
})
```

Creates an InteractiveInkFeature.

## 实例属性

### color

no setter
The ink's color.

### customBorder

no setter
The ink's optional custom border.

## 实例方法

### cancel

```dart
void cancel()
```

Called when the user input that triggered this feature's appearance was canceled.

Typically causes the ink to gradually disappear. By default this method does nothing.

### confirm

```dart
void confirm()
```

Called when the user input that triggered this feature's appearance was confirmed.

Typically causes the ink to propagate faster across the material. By default this method does nothing.

### paintInkCircle

```dart
void paintInkCircle({
  required Canvas canvas,
  required Matrix4 transform,
  required Paint paint,
  required Offset center,
  required double radius,
  TextDirection? textDirection,
  ShapeBorder? customBorder,
  BorderRadius borderRadius = BorderRadius.zero,
  RectCallback? clipCallback,
})
```

Draws an ink splash or ink ripple on the passed in [Canvas].

The [transform] argument is the [Matrix4] transform that typically shifts the coordinate space of the canvas to the space in which the ink circle is to be painted.

[center] is the [Offset] from origin of the canvas where the center of the circle is drawn.

[paint] takes a [Paint] object that describes the styles used to draw the ink circle. For example, [paint] can specify properties like color, strokewidth, colorFilter.

[radius] is the radius of ink circle to be drawn on canvas.

[clipCallback] is the callback used to obtain the [Rect] used for clipping the ink effect. If [clipCallback] is null, no clipping is performed on the ink circle.

Clipping can happen in 3 different ways: 1. If [customBorder] is provided, it is used to determine the path for clipping. 2. If [customBorder] is null, and [borderRadius] is provided, the canvas is clipped by an [RRect] created from [clipCallback] and [borderRadius]. 3. If [borderRadius] is the default [BorderRadius.zero], then the [Rect] provided by [clipCallback] is used for clipping.

[textDirection] is used by [customBorder] if it is non-null. This allows the [customBorder]'s path to be properly defined if it was the path was expressed in terms of "start" and "end" instead of "left" and "right".

For examples on how the function is used, see [InkSplash] and [InkRipple].
