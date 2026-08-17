---
title: ImageFilter
slug: ImageFilter-class
---

对光栅图像应用的一种滤镜操作。

另请参阅：

- [BackdropFilter]，一个将 [ImageFilter] 应用于其渲染内容的组件。
- [ClipRect]，与 [BackdropFilter] 搭配使用时，用于限制 [ImageFilter] 影响区域的组件。
- [ImageFiltered]，一个将 [ImageFilter] 应用于其子组件的组件。
- [SceneBuilder.pushBackdropFilter]，将此类用作背景滤镜的底层 API。
- [SceneBuilder.pushImageFilter]，将此类用作子图层滤镜的底层 API。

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

创建一个应用高斯模糊的图像滤镜。

`sigma_x` 和 `sigma_y` 分别是高斯核在 X 方向和 Y 方向上的标准差。

`tile_mode` 定义了在执行标准的、无边界模糊时，如何采样边缘像素的行为。

`bounds` 参数是可选的，启用后会开启"有界模糊"模式。当 `bounds` 非空时，图像滤镜会用透明黑色替代任何从给定边界矩形之外读取的采样值，最终的加权和会除以非透明采样值的总权重（即有效 alpha 值），从而得到不透明的输出。

有界模式可以防止边界相邻内容的颜色渗入模糊区域，通常用于模糊效果必须严格限制在某个裁剪区域内的场景，例如 iOS 风格的毛玻璃效果。

`bounds` 矩形是在画布当前坐标空间中指定的，会受到当前变换的影响；因此，在最终的画布坐标中，该边界可能并非坐标轴对齐的。

### compose

```dart
ImageFilter.compose({required ImageFilter outer, required ImageFilter inner})
```

将 `inner` 滤镜与 `outer` 滤镜组合，合并两者的效果。

创建一个单一的 [ImageFilter]，应用它时的效果与先后应用 `inner` 和 `outer` 相同，即 result = outer(inner(source))。

### dilate

```dart
ImageFilter.dilate({double radiusX = 0.0, double radiusY = 0.0})
```

创建一个图像滤镜，将每个输入像素的通道值膨胀为沿 x、y 轴给定半径范围内的最大值。

### erode

```dart
ImageFilter.erode({double radiusX = 0.0, double radiusY = 0.0})
```

创建一个滤镜，将每个输入像素的通道值腐蚀为沿 x、y 轴给定半径范围内的最小通道值。

### matrix

```dart
ImageFilter.matrix(
  Float64List matrix4, {
  FilterQuality filterQuality = FilterQuality.medium,
})
```

创建一个应用矩阵变换的图像滤镜。

例如，与 [BackdropFilter] 搭配使用时应用一个正的缩放矩阵（参阅 [Matrix4.diagonal3]），会放大背景图像。

### shader

```dart
ImageFilter.shader(FragmentShader shader)
```

从一个 [FragmentShader] 创建一个图像滤镜。

> [!WARNING] > 此 API 仅在使用 Impeller 渲染引擎时受支持。> 在其他后端上会抛出 [UnsupportedError]。

> 要在运行时检查此 API 是否受支持，请使用 [isShaderFilterSupported]。

用法示例：

```dart
if (ui.ImageFilter.isShaderFilterSupported) {
  // Use the filter...
}
```

要被引擎用于滤镜处理，这里提供的 fragment shader 有额外的要求：第一个 uniform 值必须是 vec2 类型，引擎会将其设为所绑定纹理的大小；还必须至少有一个 sampler2D uniform，其中第一个会被引擎设为包含该滤镜的输入内容。

当 Impeller 使用 OpenGL(ES) 后端时，y 轴方向是反转的。自定义 fragment shader 必须在 GLES 上反转 y 轴，否则渲染结果会是上下颠倒的。

例如，以下是一个可用于此 API 的合法 fragment shader。注意，uniform 的名称不要求取任何特定值。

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

无设置器（no setter）
当前后端是否支持 [ImageFilter.shader]。

> [!WARNING] > 只有启用 Impeller 渲染引擎时，此属性才会返回 `true`。> 当此属性为 `false` 时尝试创建 [ImageFilter.shader] 会抛出 [UnsupportedError]。

## 实例属性

### debugShortDescription

无设置器（no setter）
当此滤镜是使用 [ImageFilter.compose] 创建的复合 [ImageFilter] 的一部分时，用于展示的描述文本。
