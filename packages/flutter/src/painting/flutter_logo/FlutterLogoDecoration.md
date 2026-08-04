---
title: FlutterLogoDecoration
slug: FlutterLogoDecoration-class
---

An immutable description of how to paint Flutter's logo.

## 构造函数

### new

```dart
const FlutterLogoDecoration({
  Color textColor = const Color(0xFF757575),
  FlutterLogoStyle style = FlutterLogoStyle.markOnly,
  EdgeInsets margin = EdgeInsets.zero,
})
```

Creates a decoration that knows how to paint Flutter's logo.

The [style] controls whether and where to draw the "Flutter" label. If one is shown, the [textColor] controls the color of the label.

## 静态方法

### lerp

```dart
FlutterLogoDecoration? lerp(
  FlutterLogoDecoration? a,
  FlutterLogoDecoration? b,
  double t,
)
```

Linearly interpolate between two Flutter logo descriptions.

Interpolates both the color and the style in a continuous fashion.

If both values are null, this returns null. Otherwise, it returns a non-null value. If one of the values is null, then the result is obtained by scaling the other value's opacity and [margin].

{@macro dart.ui.shadow.lerp}

See also:

- [Decoration.lerp], which interpolates between arbitrary decorations.

## 实例属性

### margin
How far to inset the logo from the edge of the container.

### style
Whether and where to draw the "Flutter" text. By default, only the logo itself is drawn.

### textColor
The color used to paint the "Flutter" text on the logo, if [style] is [FlutterLogoStyle.horizontal] or [FlutterLogoStyle.stacked].

If possible, the default (a medium grey) should be used against a white background.

