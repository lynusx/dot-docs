---
title: TextureBox
slug: TextureBox-class
---

一个映射了后端纹理的矩形。

后端纹理是可以应用（映射）到 Flutter 视图某个区域的图像。它们通过特定平台的纹理注册表创建、管理和更新。这通常由与宿主平台视频播放器、摄像头、OpenGL API 或类似图像源集成的插件完成。

纹理盒使用一个整数 ID 来引用其后端纹理。纹理 ID 从纹理注册表获取，作用域限定于该 Flutter 视图。纹理注销后，其 ID 可能会被复用，具体取决于注册表的实现。使用注册表当前未知的纹理 ID，会静默地得到一个空白矩形。

纹理盒会按后端的指示自主重绘（例如在新视频帧到达时）。这类重绘通常不涉及执行 Dart 代码。

该矩形的尺寸由父级决定，纹理会自动缩放以适应该尺寸。

另请参阅：

- [TextureRegistry](/javadoc/io/flutter/view/TextureRegistry.html)，了解如何在 Android 上创建和管理后端纹理。
- [TextureRegistry Protocol](/ios-embedder/protocol_flutter_texture_registry-p.html)，了解如何在 iOS 上创建和管理后端纹理。

## 构造函数

### new

```dart
TextureBox({
  required int textureId,
  bool freeze = false,
  FilterQuality filterQuality = FilterQuality.low,
})
```

创建一个由 [textureId] 标识的纹理支撑的盒子，并使用 [filterQuality] 设置纹理的 [FilterQuality]。

## 实例属性

### filterQuality

no setter
{@macro flutter.widgets.Texture.filterQuality}

### freeze

no setter
为 true 时，该纹理不会被新帧更新。

### textureId

no setter
后端纹理的标识。
