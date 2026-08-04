---
title: ImageFilter
slug: ImageFilter-class
---

A filter operation to apply to a raster image.

See also:

- [BackdropFilter], a widget that applies [ImageFilter] to its rendering.
- [ClipRect], a widget that limits the area affected by the [ImageFilter] when used with [BackdropFilter].
- [ImageFiltered], a widget that applies [ImageFilter] to its children.
- [SceneBuilder.pushBackdropFilter], which is the low-level API for using this class as a backdrop filter.
- [SceneBuilder.pushImageFilter], which is the low-level API for using this class as a child layer filter.

## 构造函数

### blur

```dart
ImageFilter.blur({
  double sigmaX = 0.0,
  double sigmaY = 0.0,
  TileMode? tileMode,
  Rect? bounds,
})
```

Creates an image filter that applies a Gaussian blur.

The `sigma_x` and `sigma_y` are the standard deviation of the Gaussian kernel in the X direction and the Y direction, respectively.

The `tile_mode` defines the behavior of sampling pixels at the edges when performing a standard, unbounded blur.

The `bounds` argument is optional and enables "bounded blur" mode. When `bounds` is non-null, the image filter substitutes transparent black for any sample it reads from outside the defined bounding rectangle. The final weighted sum is then divided by the total weight of the non-transparent samples (the effective alpha), resulting in opaque output.

The bounded mode prevents color bleeding from content adjacent to the bounds into the blurred area, and is typically used when the blur must be strictly contained within a clipped region, such as for iOS-style frosted glass effects.

The `bounds` rectangle is specified in the canvas's current coordinate space and is affected by the current transform; consequently, the bounds may not be axis-aligned in the final canvas coordinates.

### compose

```dart
ImageFilter.compose({required ImageFilter outer, required ImageFilter inner})
```

Composes the `inner` filter with `outer`, to combine their effects.

Creates a single [ImageFilter] that when applied, has the same effect as subsequently applying `inner` and `outer`, i.e., result = outer(inner(source)).

### dilate

```dart
ImageFilter.dilate({double radiusX = 0.0, double radiusY = 0.0})
```

Creates an image filter that dilates each input pixel's channel values to the max value within the given radii along the x and y axes.

### erode

```dart
ImageFilter.erode({double radiusX = 0.0, double radiusY = 0.0})
```

Create a filter that erodes each input pixel's channel values to the minimum channel value within the given radii along the x and y axes.

### matrix

```dart
ImageFilter.matrix(
  Float64List matrix4, {
  FilterQuality filterQuality = FilterQuality.medium,
})
```

Creates an image filter that applies a matrix transformation.

For example, applying a positive scale matrix (see [Matrix4.diagonal3]) when used with [BackdropFilter] would magnify the background image.

### shader

```dart
ImageFilter.shader(FragmentShader shader)
```

Creates an image filter from a [FragmentShader].

> [!WARNING] > This API is only supported when using the Impeller rendering engine. > On other backends, an [UnsupportedError] will be thrown.

> To check at runtime whether this API is supported, use [isShaderFilterSupported].

Example usage:

```dart
if (ui.ImageFilter.isShaderFilterSupported) {
  // Use the filter...
}
```

The fragment shader provided here has additional requirements to be used by the engine for filtering. The first uniform value must be a vec2, this will be set by the engine to the size of the bound texture. There must also be at least one sampler2D uniform, the first of which will be set by the engine to contain the filter input.

When Impeller uses the OpenGL(ES) backend, the y-axis direction is reversed. Custom fragment shaders must invert the y-axis on GLES or they will render upside-down.

For example, the following is a valid fragment shader that can be used with this API. Note that the uniform names are not required to have any particular value.

```glsl
#include <flutter/runtime_effect.glsl>

uniform vec2 u_size;
uniform float u_time;

uniform sampler2D u_texture_input;

out vec4 frag_color;

void main() {
  vec2 uv = FlutterFragCoord().xy / u_size;
// Reverse y axis for OpenGL backend.
#ifdef IMPELLER_TARGET_OPENGLES
  uv.y = 1.0 - uv.y
#endif
  frag_color = texture(u_texture_input, uv) * u_time;

}

```

## 静态属性

### isShaderFilterSupported
no setter
Whether [ImageFilter.shader] is supported on the current backend.

> [!WARNING] > This property will only return true when the Impeller rendering engine is enabled. > Attempting to create an [ImageFilter.shader] when this property is `false` will throw an [UnsupportedError].

## 实例属性

### debugShortDescription
no setter
The description text to show when the filter is part of a composite [ImageFilter] created using [ImageFilter.compose].

