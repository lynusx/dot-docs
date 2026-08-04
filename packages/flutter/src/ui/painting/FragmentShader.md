---
title: FragmentShader
slug: FragmentShader-class
---

A [Shader] generated from a [FragmentProgram].

Instances of this class can be obtained from the [FragmentProgram.fragmentShader] method. The float uniforms list is initialized to the size expected by the shader and is zero-filled. Uniforms of float type can then be set by calling [setFloat]. Sampler uniforms are set by calling [setImageSampler].

A [FragmentShader] can be re-used, and this is an efficient way to avoid allocating and re-initializing the uniform buffer and samplers. However, if two [FragmentShader] objects with different float uniforms or samplers are required to exist simultaneously, they must be obtained from two different calls to [FragmentProgram.fragmentShader].

## 实例方法

### dispose

```dart
void dispose()
```

override
Releases the native resources held by the [FragmentShader].

After this method is called, calling methods on the shader, or attaching it to a [Paint] object will fail with an exception. Calling [dispose] twice will also result in an exception being thrown.

### getImageSampler

```dart
ImageSamplerSlot getImageSampler(String name)
```

Access the [ImageSamplerSlot] binding associated with the sampler named [name].

The index provided to setImageSampler is the index of the sampler uniform defined in the fragment program, excluding all non-sampler uniforms.

### getUniformFloat

```dart
UniformFloatSlot getUniformFloat(String name, [int? index])
```

Access the float binding for uniform named [name] with optional offset [index]. Example [index] values: 1 for 'foo.y', 2 for 'foo.b'.

Example:

```glsl
uniform float uScale;
uniform sampler2D uTexture;
uniform vec2 uMagnitude;
uniform vec4 uColor;
```

```dart
void updateShader(ui.FragmentShader shader) {
  shader.getUniformFloat('uScale');
  shader.getUniformFloat('uMagnitude', 0);
  shader.getUniformFloat('uMagnitude', 1);
  shader.getUniformFloat('uColor', 0);
  shader.getUniformFloat('uColor', 1);
  shader.getUniformFloat('uColor', 2);
  shader.getUniformFloat('uColor', 3);
}
```

### getUniformFloatArray

```dart
UniformArray<UniformFloatSlot> getUniformFloatArray(String name)
```

Access the binding for a float[] uniform named [name].

Example:

```glsl
uniform float[10] uValues;
```

```dart
void updateShader(ui.FragmentShader shader) {
  final ui.UniformArray<ui.UniformFloatSlot> values = shader.getUniformFloatArray('uValues');
  values[2].set(1.0);
}
```

### getUniformMat2

```dart
UniformMat2Slot getUniformMat2(String name)
```

Access the float binding for a mat2 uniform named [name].

Example:

```glsl
uniform mat2 uIdentity;
```

```dart
void updateShader(ui.FragmentShader shader) {
  shader.getUniformMat2('uIdentity');
}
```

### getUniformMat2Array

```dart
UniformArray<UniformMat2Slot> getUniformMat2Array(String name)
```

Access the binding for a mat2[] uniform named [name].

Example:

```glsl
uniform mat2[10] uMatricies;
```

```dart
void updateShader(ui.FragmentShader shader) {
  final ui.UniformArray<ui.UniformMat2Slot> mats = shader.getUniformMat2Array('uMatricies');
  mats[0].set(
    1.0, 0.0,
    1.0, 0.5
  );
}
```

### getUniformMat3

```dart
UniformMat3Slot getUniformMat3(String name)
```

Access the float binding for a mat3 uniform named [name].

Example:

```glsl
uniform mat3 uIdentity;
```

```dart
void updateShader(ui.FragmentShader shader) {
  shader.getUniformMat3('uIdentity');
}
```

### getUniformMat3Array

```dart
UniformArray<UniformMat3Slot> getUniformMat3Array(String name)
```

Access the binding for a mat3[] uniform named [name].

Example:

```glsl
uniform mat3[10] uMatricies;
```

```dart
void updateShader(ui.FragmentShader shader) {
  final ui.UniformArray<ui.UniformMat3Slot> mats = shader.getUniformMat3Array('uMatricies');
  mats[0].set(
    1.0, 0.0, 0.0,
    1.0, 0.5, 0.0,
    1.0, 0.3, 1.2
  );
}
```

### getUniformMat4

```dart
UniformMat4Slot getUniformMat4(String name)
```

Access the float binding for a mat4 uniform named [name].

Example:

```glsl
uniform mat4 uIdentity;
```

```dart
void updateShader(ui.FragmentShader shader) {
  shader.getUniformMat4('uIdentity');
}
```

### getUniformMat4Array

```dart
UniformArray<UniformMat4Slot> getUniformMat4Array(String name)
```

Access the binding for a mat4[] uniform named [name].

Example:

```glsl
uniform mat4[10] uMatricies;
```

```dart
void updateShader(ui.FragmentShader shader) {
  final ui.UniformArray<ui.UniformMat4Slot> mats = shader.getUniformMat4Array('uMatricies');
  mats[0].set(
    1.0, 0.0, 0.0, 1.0,
    1.0, 0.5, 0.0, 0.4,
    1.0, 0.3, 1.2, 0.2,
    0.0, 0.0, 1.0, 0.3,
  );
}
```

### getUniformVec2

```dart
UniformVec2Slot getUniformVec2(String name)
```

Access the float binding for a vec2 uniform named [name].

Example:

```glsl
uniform float uScale;
uniform vec2 uMagnitude;
```

```dart
void updateShader(ui.FragmentShader shader) {
  shader.getUniformFloat('uScale');
  shader.getUniformVec2('uMagnitude');
}
```

### getUniformVec2Array

```dart
UniformArray<UniformVec2Slot> getUniformVec2Array(String name)
```

Access the binding for a vec2[] uniform named [name].

Example:

```glsl
uniform vec2[10] uPositions;
```

```dart
void updateShader(ui.FragmentShader shader) {
  final ui.UniformArray<ui.UniformVec2Slot> positions = shader.getUniformVec2Array('uPositions');
  positions[2].set(6.0, 7.0);
}
```

### getUniformVec3

```dart
UniformVec3Slot getUniformVec3(String name)
```

Access the float binding for a vec3 uniform named [name].

Example:

```glsl
uniform float uScale;
uniform vec3 uScaledTime;
```

```dart
void updateShader(ui.FragmentShader shader) {
  shader.getUniformFloat('uScale');
  shader.getUniformVec3('uScaledTime');
}
```

### getUniformVec3Array

```dart
UniformArray<UniformVec3Slot> getUniformVec3Array(String name)
```

Access the binding for a vec3[] uniform named [name].

Example:

```glsl
uniform vec3[10] uColors;
```

```dart
void updateShader(ui.FragmentShader shader) {
  final ui.UniformArray<ui.UniformVec3Slot> colors = shader.getUniformVec3Array('uColors');
  colors[0].set(1.0, 0.0, 1.0);
}
```

### getUniformVec4

```dart
UniformVec4Slot getUniformVec4(String name)
```

Access the float binding for a vec4 uniform named [name].

Example:

```glsl
uniform float uScale;
uniform vec4 uColor;
```

```dart
void updateShader(ui.FragmentShader shader) {
  shader.getUniformFloat('uScale');
  shader.getUniformVec4('uColor');
}
```

### getUniformVec4Array

```dart
UniformArray<UniformVec4Slot> getUniformVec4Array(String name)
```

Access the binding for a vec4[] uniform named [name].

Example:

```glsl
uniform vec4[10] uColors;
```

```dart
void updateShader(ui.FragmentShader shader) {
  final ui.UniformArray<ui.UniformVec4Slot> colors = shader.getUniformVec4Array('uColors');
  colors[0].set(1.0, 0.0, 1.0, 0.5);
}
```

### setFloat

```dart
void setFloat(int index, double value)
```

Sets the float uniform at [index] to [value].

All uniforms defined in a fragment shader that are not samplers must be set through this method. This includes floats and vec2, vec3, and vec4. The correct index for each uniform is determined by the order of the uniforms as defined in the fragment program, ignoring any samplers. For data types that are composed of multiple floats such as a vec4, more than one call to [setFloat] is required.

For example, given the following uniforms in a fragment program:

```glsl
uniform float uScale;
uniform sampler2D uTexture;
uniform vec2 uMagnitude;
uniform vec4 uColor;
```

Then the corresponding Dart code to correctly initialize these uniforms is:

```dart
void updateShader(ui.FragmentShader shader, Color color, ui.Image image) {
  shader.setFloat(0, 23);  // uScale
  shader.setFloat(1, 114); // uMagnitude x
  shader.setFloat(2, 83);  // uMagnitude y

  // Convert color to premultiplied opacity.
  shader.setFloat(3, color.r * color.a); // uColor r
  shader.setFloat(4, color.g * color.a); // uColor g
  shader.setFloat(5, color.b * color.a); // uColor b
  shader.setFloat(6, color.a);           // uColor a

  // initialize sampler uniform.
  shader.setImageSampler(0, image);
}
```

Note how the indexes used does not count the `sampler2D` uniform. This uniform will be set separately with [setImageSampler], with the index starting over at 0.

Any float uniforms that are left uninitialized will default to `0`.

### setImageSampler

```dart
void setImageSampler(
  int index,
  Image image, {
  FilterQuality filterQuality = FilterQuality.none,
})
```

Sets the sampler uniform at [index] to [image].

The index provided to setImageSampler is the index of the sampler uniform defined in the fragment program, excluding all non-sampler uniforms.

The optional [filterQuality] argument may be provided to set the quality level used to sample the image. By default, it is set to [FilterQuality.none].

All the sampler uniforms that a shader expects must be provided or the results will be undefined.

