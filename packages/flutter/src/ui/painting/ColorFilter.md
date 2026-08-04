---
title: ColorFilter
slug: ColorFilter-class
---

A description of a color filter to apply when drawing a shape or compositing a layer with a particular [Paint]. A color filter is a function that takes two colors, and outputs one color. When applied during compositing, it is independently applied to each pixel of the layer being drawn before the entire layer is merged with the destination.

Instances of this class are used with [Paint.colorFilter] on [Paint] objects.

## 构造函数

### linearToSrgbGamma

```dart
const ColorFilter.linearToSrgbGamma()
```

Construct a color filter that applies the sRGB gamma curve to the RGB channels.

### matrix

```dart
const ColorFilter.matrix(List<double> matrix)
```

Construct a color filter from a 4x5 row-major matrix. The matrix is interpreted as a 5x5 matrix, where the fifth row is the identity configuration.

Every pixel's color value, represented as an `[R, G, B, A]`, is matrix multiplied to create a new color:

| R' |   | a00 a01 a02 a03 a04 |   | R | | G' |   | a10 a11 a12 a13 a14 |   | G | | B' | = | a20 a21 a22 a23 a24 | * | B | | A' |   | a30 a31 a32 a33 a34 |   | A | | 1  |   |  0   0   0   0   1  |   | 1 |

The matrix is in row-major order and the translation column is specified in unnormalized, 0...255, space. For example, the identity matrix is:

```dart
const ColorFilter identity = ColorFilter.matrix(<double>[
  1, 0, 0, 0, 0,
  0, 1, 0, 0, 0,
  0, 0, 1, 0, 0,
  0, 0, 0, 1, 0,
]);
```

## Examples

An inversion color matrix:

```dart
const ColorFilter invert = ColorFilter.matrix(<double>[
  -1,  0,  0, 0, 255,
   0, -1,  0, 0, 255,
   0,  0, -1, 0, 255,
   0,  0,  0, 1,   0,
]);
```

A sepia-toned color matrix (values based on the [Filter Effects Spec](https://www.w3.org/TR/filter-effects-1/#sepiaEquivalent)):

```dart
const ColorFilter sepia = ColorFilter.matrix(<double>[
  0.393, 0.769, 0.189, 0, 0,
  0.349, 0.686, 0.168, 0, 0,
  0.272, 0.534, 0.131, 0, 0,
  0,     0,     0,     1, 0,
]);
```

A greyscale color filter (values based on the [Filter Effects Spec](https://www.w3.org/TR/filter-effects-1/#grayscaleEquivalent)):

```dart
const ColorFilter greyscale = ColorFilter.matrix(<double>[
  0.2126, 0.7152, 0.0722, 0, 0,
  0.2126, 0.7152, 0.0722, 0, 0,
  0.2126, 0.7152, 0.0722, 0, 0,
  0,      0,      0,      1, 0,
]);
```

### mode

```dart
const ColorFilter.mode(Color color, BlendMode blendMode)
```

Creates a color filter that applies the blend mode given as the second argument. The source color is the one given as the first argument, and the destination color is the one from the layer being composited.

The output of this filter is then composited into the background according to the [Paint.blendMode], using the output of this filter as the source and the background as the destination.

### saturation

```dart
ColorFilter.saturation(double saturation)
```

Creates a color filter that applies the given saturation to the RGB channels.

### srgbToLinearGamma

```dart
const ColorFilter.srgbToLinearGamma()
```

Creates a color filter that applies the inverse of the sRGB gamma curve to the RGB channels.

