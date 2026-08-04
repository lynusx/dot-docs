---
title: Color
slug: Color-class
---

An immutable color value in ARGB format.

Consider the light teal of the [Flutter logo](https://flutter.dev/brand). It is fully opaque, with a red [r] channel value of `0.2588` (or `0x42` or `66` as an 8-bit value), a green [g] channel value of `0.6471` (or `0xA5` or `165` as an 8-bit value), and a blue [b] channel value of `0.9608` (or `0xF5` or `245` as an 8-bit value). In a common [CSS hex color syntax](https://developer.mozilla.org/en-US/docs/Web/CSS/hex-color) for RGB color values, it would be described as `#42A5F5`.

Here are some ways it could be constructed:

```dart
const Color c1 = Color.from(alpha: 1.0, red: 0.2588, green: 0.6471, blue: 0.9608);
const Color c2 = Color(0xFF42A5F5);
const Color c3 = Color.fromARGB(0xFF, 0x42, 0xA5, 0xF5);
const Color c4 = Color.fromARGB(255, 66, 165, 245);
const Color c5 = Color.fromRGBO(66, 165, 245, 1.0);
```

If you are having a problem with [Color.new] wherein it seems your color is just not painting, check to make sure you are specifying the full 8 hexadecimal digits. If you only specify six, then the leading two digits are assumed to be zero, which means fully-transparent:

```dart
const Color c1 = Color(0xFFFFFF); // fully transparent white (invisible)
const Color c2 = Color(0xFFFFFFFF); // fully opaque white (visible)

// Or use double-based channel values:
const Color c3 = Color.from(alpha: 1.0, red: 1.0, green: 1.0, blue: 1.0);
```

[Color]'s color components are stored as floating-point values. Care should be taken if one does not want the literal equality provided by `operator==`. To test equality inside of Flutter tests consider using [`isSameColorAs`][].

See also:

- [Colors](https://api.flutter.dev/flutter/material/Colors-class.html), which defines the colors found in the Material Design specification.
- [`isSameColorAs`][], a Matcher to handle floating-point deltas when checking [Color] equality.

[`isSameColorAs`]: https://api.flutter.dev/flutter/flutter_test/isSameColorAs.html

## 构造函数

### new

```dart
const Color(int value)
```

Construct an [ColorSpace.sRGB] color from the lower 32 bits of an [int].

The bits are interpreted as follows:

- Bits 24-31 are the alpha value.
- Bits 16-23 are the red value.
- Bits 8-15 are the green value.
- Bits 0-7 are the blue value.

In other words, if AA is the alpha value in hex, RR the red value in hex, GG the green value in hex, and BB the blue value in hex, a color can be expressed as `Color(0xAARRGGBB)`.

For example, to get a fully opaque orange, you would use `const Color(0xFFFF9000)` (`FF` for the alpha, `FF` for the red, `90` for the green, and `00` for the blue).

{@template dart.ui.Color.componentsStoredAsFloatingPoint}
> [!NOTE] > Each color is stored as floating-point color components, where the final > value of each component is approximated by storing `c / 255`, where `c` is one of the four components (alpha, red, green, blue).
{@endtemplate}

### from

```dart
const Color.from({
  required double alpha,
  required double red,
  required double green,
  required double blue,
  ColorSpace colorSpace = ColorSpace.sRGB,
})
```

Construct a color with floating-point color components.

Color components allows arbitrary bit depths for color components to be be supported. The values are interpreted relative to the [ColorSpace] argument.

## Example

```dart
// Fully opaque maximum red color
const Color c1 = Color.from(alpha: 1.0, red: 1.0, green: 0.0, blue: 0.0);

// Partially transparent moderately blue and green color
const Color c2 = Color.from(alpha: 0.5, red: 0.0, green: 0.5, blue: 0.5);

// Fully transparent color
const Color c3 = Color.from(alpha: 0.0, red: 0.0, green: 0.0, blue: 0.0);
```

### fromARGB

```dart
const Color.fromARGB(int a, int r, int g, int b)
```

Construct an sRGB color from the lower 8 bits of four integers.

- `a` is the alpha value, with 0 being transparent and 255 being fully opaque.
- `r` is [red], from 0 to 255.
- `g` is [green], from 0 to 255.
- `b` is [blue], from 0 to 255.

Out of range values are brought into range using modulo 255.

See also [fromRGBO], which takes the alpha value as a floating point value.

{@macro dart.ui.Color.componentsStoredAsFloatingPoint}

### fromRGBO

```dart
const Color.fromRGBO(int r, int g, int b, double opacity)
```

Create an sRGB color from red, green, blue, and opacity, similar to `rgba()` in CSS.

- `r` is [red], from 0 to 255.
- `g` is [green], from 0 to 255.
- `b` is [blue], from 0 to 255.
- `opacity` is alpha channel of this color as a double, with 0.0 being transparent and 1.0 being fully opaque.

Out of range values are brought into range using modulo 255.

See also [fromARGB], which takes the opacity as an integer value.

{@macro dart.ui.Color.componentsStoredAsFloatingPoint}

## 静态方法

### alphaBlend

```dart
Color alphaBlend(Color foreground, Color background)
```

Combine the foreground color as a transparent color over top of a background color, and return the resulting combined color.

This uses standard alpha blending ("SRC over DST") rules to produce a blended color from two colors. This can be used as a performance enhancement when trying to avoid needless alpha blending compositing operations for two things that are solid colors with the same shape, but overlay each other: instead, just paint one with the combined color.

### getAlphaFromOpacity

```dart
int getAlphaFromOpacity(double opacity)
```

Returns an alpha value representative of the provided [opacity] value.

The [opacity] value may not be null.

### lerp

```dart
Color? lerp(Color? x, Color? y, double t)
```

Linearly interpolate between two colors.

This is intended to be fast but as a result may be ugly. Consider [HSVColor] or writing custom logic for interpolating colors.

If either color is null, this function linearly interpolates from a transparent instance of the other color. This is usually preferable to interpolating from [material.Colors.transparent] (`const Color(0x00000000)`), which is specifically transparent _black_.

The `t` argument represents position on the timeline, with 0.0 meaning that the interpolation has not started, returning `a` (or something equivalent to `a`), 1.0 meaning that the interpolation has finished, returning `b` (or something equivalent to `b`), and values in between meaning that the interpolation is at the relevant point on the timeline between `a` and `b`. The interpolation can be extrapolated beyond 0.0 and 1.0, so negative values and values greater than 1.0 are valid (and can easily be generated by curves such as [Curves.elasticInOut]). Each channel will be clamped to the range 0 to 255.

Values for `t` are usually obtained from an [Animation<double>], such as an [AnimationController].

If the two colors are in different color spaces, both are converted to the wider gamut color space before interpolating. The result will be in the wider gamut color space. For example, interpolating between an sRGB color and a Display P3 color will produce a Display P3 result.

## 实例属性

### a
The alpha channel of this color.

### alpha
no setter
The alpha channel of this color in an 8 bit value.

A value of 0 means this color is fully transparent. A value of 255 means this color is fully opaque.

### b
The blue channel of this color.

### blue
no setter
The blue channel of this color in an 8 bit value.

### colorSpace
The color space of this color.

### g
The green channel of this color.

### green
no setter
The green channel of this color in an 8 bit value.

### opacity
no setter
The alpha channel of this color as a double.

A value of 0.0 means this color is fully transparent. A value of 1.0 means this color is fully opaque.

### r
The red channel of this color.

### red
no setter
The red channel of this color in an 8 bit value.

### value
no setter
A 32 bit value representing this color.

This getter is a _stub_. It is recommended instead to use the explicit [toARGB32] method.

## 实例方法

### computeLuminance

```dart
double computeLuminance()
```

Returns a brightness value between 0 for darkest and 1 for lightest.

Represents the relative luminance of the color. This value is computationally expensive to calculate.

See <https://en.wikipedia.org/wiki/Relative_luminance>.

### toARGB32

```dart
int toARGB32()
```

Returns a 32-bit value representing this color.

The returned value is compatible with the default constructor ([Color.new]) but does _not_ guarantee to result in the same color due to [imprecisions in numeric conversions](https://en.wikipedia.org/wiki/Floating-point_error_mitigation).

Unlike accessing the floating point equivalent channels individually ([a], [r], [g], [b]), this method is intentionally _lossy_, and scales each channel using `(channel * 255.0).round().clamp(0, 255)`.

While useful for storing a 32-bit integer value, prefer accessing the individual channels (and storing the double equivalent) where higher precision is required.

The bits are assigned as follows:

- Bits 24-31 represents the [a] channel as an 8-bit unsigned integer.
- Bits 16-23 represents the [r] channel as an 8-bit unsigned integer.
- Bits 8-15 represents the [g] channel as an 8-bit unsigned integer.
- Bits 0-7 represents the [b] channel as an 8-bit unsigned integer.

> [!WARNING] > The value returned by this getter implicitly converts floating-point > component values (such as `0.5`) into their 8-bit equivalent by using > the [toARGB32] method; the returned value is not guaranteed to be stable > across different platforms or executions due to the complexity of > floating-point math.

### withAlpha

```dart
Color withAlpha(int a)
```

Returns a new color that matches this color with the alpha channel replaced with `a` (which ranges from 0 to 255).

Out of range values will have unexpected effects.

### withBlue

```dart
Color withBlue(int b)
```

Returns a new color that matches this color with the blue channel replaced with `b` (which ranges from 0 to 255).

Out of range values will have unexpected effects.

### withGreen

```dart
Color withGreen(int g)
```

Returns a new color that matches this color with the green channel replaced with `g` (which ranges from 0 to 255).

Out of range values will have unexpected effects.

### withOpacity

```dart
Color withOpacity(double opacity)
```

Returns a new color that matches this color with the alpha channel replaced with the given `opacity` (which ranges from 0.0 to 1.0).

Out of range values will have unexpected effects.

### withRed

```dart
Color withRed(int r)
```

Returns a new color that matches this color with the red channel replaced with `r` (which ranges from 0 to 255).

Out of range values will have unexpected effects.

### withValues

```dart
Color withValues({
  double? alpha,
  double? red,
  double? green,
  double? blue,
  ColorSpace? colorSpace,
})
```

Returns a new color with the provided components updated.

Each component ([alpha], [red], [green], [blue]) represents a floating-point value; see [Color.from] for details and examples.

If [colorSpace] is provided, and is different than the current color space, the component values are updated before transforming them to the provided [ColorSpace].

Example:
```dart
import 'dart:ui';
/// Create a color with 50% opacity.
Color makeTransparent(Color color) => color.withValues(alpha: 0.5);
```

