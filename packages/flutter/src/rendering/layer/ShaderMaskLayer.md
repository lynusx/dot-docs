---
title: ShaderMaskLayer
slug: ShaderMaskLayer-class
---

A composited layer that applies a shader to its children.

The shader is only applied inside the given [maskRect]. The shader itself uses the top left of the [maskRect] as its origin.

The [maskRect] does not affect the positions of any child layers.

## 构造函数

### new

```dart
ShaderMaskLayer({Shader? shader, Rect? maskRect, BlendMode? blendMode})
```

Creates a shader mask layer.

The [shader], [maskRect], and [blendMode] properties must be non-null before the compositing phase of the pipeline.

## 实例属性

### blendMode
no setter
The blend mode to apply when blending the shader with the children.

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

### maskRect
no setter
The position and size of the shader.

The [shader] is only rendered inside this rectangle, using the top left of the rectangle as its origin.

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

### shader
no setter
The shader to apply to the children.

The origin of the shader (e.g. of the coordinate system used by the `from` and `to` arguments to [ui.Gradient.linear]) is at the top left of the [maskRect].

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

See also:

- [ui.Gradient] and [ui.ImageShader], two shader types that can be used.

