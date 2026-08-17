---
title: FragmentShader
slug: FragmentShader-class
---

从 [FragmentProgram] 生成的 [Shader]。

此类的实例可通过 [FragmentProgram.fragmentShader] 方法获取。float uniform 列表会初始化为着色器所需的大小，并填充为零。之后可通过调用 [setFloat] 设置 float 类型的 uniform，通过调用 [setImageSampler] 设置采样器 uniform。

[FragmentShader] 可以重复使用，这是避免重新分配并初始化 uniform 缓冲区和采样器的一种高效方式。但是，如果需要同时存在两个具有不同 float uniform 或采样器的 [FragmentShader] 对象，就必须通过两次不同的 [FragmentProgram.fragmentShader] 调用分别获取。

## 实例方法

### dispose

```dart
void dispose()
```

重写（override）
释放 [FragmentShader] 持有的原生资源。

调用此方法后，再调用该着色器上的方法，或将其附加到 [Paint] 对象，都会因异常而失败。多次调用 [dispose] 同样会抛出异常。

### getImageSampler

```dart
ImageSamplerSlot getImageSampler(String name)
```

访问与名为 [name] 的采样器相关联的 [ImageSamplerSlot] 绑定。

传给 setImageSampler 的索引，是该采样器 uniform 在 fragment program 中定义的索引，不计入所有非采样器 uniform。

### getUniformFloat

```dart
UniformFloatSlot getUniformFloat(String name, [int? index])
```

访问名为 [name] 的 uniform 的 float 绑定，可选带偏移量 [index]。[index] 取值示例：`.y` 为 1，`.b` 为 2。

示例：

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

访问名为 [name] 的 float[] uniform 的绑定。

示例：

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

访问名为 [name] 的 mat2 uniform 的 float 绑定。

示例：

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

访问名为 [name] 的 mat2[] uniform 的绑定。

示例：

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

访问名为 [name] 的 mat3 uniform 的 float 绑定。

示例：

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

访问名为 [name] 的 mat3[] uniform 的绑定。

示例：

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

访问名为 [name] 的 mat4 uniform 的 float 绑定。

示例：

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

访问名为 [name] 的 mat4[] uniform 的绑定。

示例：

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

访问名为 [name] 的 vec2 uniform 的 float 绑定。

示例：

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

访问名为 [name] 的 vec2[] uniform 的绑定。

示例：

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

访问名为 [name] 的 vec3 uniform 的 float 绑定。

示例：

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

访问名为 [name] 的 vec3[] uniform 的绑定。

示例：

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

访问名为 [name] 的 vec4 uniform 的 float 绑定。

示例：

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

访问名为 [name] 的 vec4[] uniform 的绑定。

示例：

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

将索引 [index] 处的 float uniform 设为 [value]。

fragment shader 中定义的所有非采样器 uniform 都必须通过此方法设置，包括 float 以及 vec2、vec3、vec4。每个 uniform 的正确索引由其在 fragment program 中定义的顺序决定，不计入任何采样器。对于由多个 float 组成的数据类型（如 vec4），需要多次调用 [setFloat]。

例如，给定 fragment program 中如下 uniform：

```glsl
uniform float uScale;
uniform sampler2D uTexture;
uniform vec2 uMagnitude;
uniform vec4 uColor;
```

正确初始化这些 uniform 对应的 Dart 代码为：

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

注意，这里使用的索引不计入 `sampler2D` uniform，该 uniform 需要另外通过 [setImageSampler] 设置，其索引从 0 重新开始计数。

任何未被初始化的 float uniform 都会默认为 `0`。

### setImageSampler

```dart
void setImageSampler(
  int index,
  Image image, {
  FilterQuality filterQuality = FilterQuality.none,
})
```

将索引 [index] 处的采样器 uniform 设为 [image]。

传给 setImageSampler 的索引，是该采样器 uniform 在 fragment program 中定义的索引，不计入所有非采样器 uniform。

可选提供 [filterQuality] 参数，用于设置采样该图像时使用的质量等级，默认值为 [FilterQuality.none]。

必须提供着色器所需的全部采样器 uniform，否则结果将是未定义的。
