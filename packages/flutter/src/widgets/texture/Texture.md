---
title: Texture
slug: Texture-class
---

一个矩形区域，用于映射后端纹理（backend texture）。

后端纹理是可以应用（映射）到 Flutter 视图某一区域的图像。它们通过平台特定的纹理注册表（texture registry）创建、管理和更新。这通常由与宿主平台的视频播放器、相机或 OpenGL API 或类似图像来源集成的插件来完成。

纹理组件（texture widget）通过一个整数 ID 引用其后端纹理。纹理 ID 从纹理注册表获取，作用范围限定于对应的 Flutter 视图。注销后，纹理 ID 可能会被注册表酌情重新使用。使用注册表当前未知的纹理 ID，会静默地显示为一个空白矩形。

纹理组件由后端自主决定重绘时机（例如在新视频帧到达时）。这种重绘通常不涉及执行 Dart 代码。

矩形的大小由其父组件决定，纹理会自动缩放以适应该大小。

另请参阅：

- [TextureRegistry](/javadoc/io/flutter/view/TextureRegistry.html)：了解如何在 Android 上创建和管理后端纹理。
- [TextureRegistry Protocol](/ios-embedder/protocol_flutter_texture_registry-p.html)：了解如何在 iOS 上创建和管理后端纹理。

## 构造函数

### new

```dart
const Texture({
  Key? key,
  required int textureId,
  bool freeze = false,
  FilterQuality filterQuality = FilterQuality.low,
})
```

创建一个由 [textureId] 标识的纹理支撑的组件，并使用 [filterQuality] 设置该纹理的 [FilterQuality]。

## 实例属性

### filterQuality

{@template flutter.widgets.Texture.filterQuality}
对纹理进行采样并在屏幕上渲染时的质量。

当纹理被缩放时，默认使用 [FilterQuality.low]，以获得更高质量但速度较慢的插值（通常为双线性插值）。也可以将其改为 [FilterQuality.none]，以获得质量较低但速度更快的插值（通常为最近邻插值）。更多选项另请参阅 [FilterQuality.medium] 和 [FilterQuality.high]。
{@endtemplate}

### freeze

为 true 时，纹理将不会随新帧更新。

### textureId

后端纹理的标识。
