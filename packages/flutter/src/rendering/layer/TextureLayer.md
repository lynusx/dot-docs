---
title: TextureLayer
slug: TextureLayer-class
---

一个将后端纹理映射到矩形区域的组合图层。

后端纹理是可以应用（映射）到 Flutter 视图某个区域的图像。它们通过特定平台的纹理注册表创建、管理和更新。这通常由与宿主平台视频播放器、摄像头、OpenGL API 或类似图像源集成的插件完成。

纹理图层使用一个整数 ID 来引用其后端纹理。纹理 ID 从纹理注册表获取，作用域限定于该 Flutter 视图。纹理注销后，其 ID 可能会被复用，具体取决于注册表的实现。使用注册表当前未知的纹理 ID，会静默地得到一个空白矩形。

一旦插入图层树，纹理图层会按后端的指示自主重绘（例如在新视频帧到达时）。这类重绘通常不涉及执行 Dart 代码。

纹理图层始终是图层树中的叶子节点。

另请参阅：

- [TextureRegistry](/javadoc/io/flutter/view/TextureRegistry.html)，了解如何在 Android 上创建和管理后端纹理。
- [TextureRegistry Protocol](/ios-embedder/protocol_flutter_texture_registry-p.html)，了解如何在 iOS 上创建和管理后端纹理。

## 构造函数

### new

```dart
TextureLayer({
  required Rect rect,
  required int textureId,
  bool freeze = false,
  ui.FilterQuality filterQuality = ui.FilterQuality.low,
})
```

创建一个以 [rect] 为边界、后端纹理由 [textureId] 标识的纹理图层；如果 [freeze] 为 true，新的纹理帧将不会填充到该纹理中；并使用 [filterQuality] 设置图层的 [FilterQuality]。

## 实例属性

### filterQuality

{@macro flutter.widgets.Texture.filterQuality}

### freeze

为 true 时，该纹理不会被新帧更新。

这用于调整已嵌入 Android 视图的大小：在调整大小期间，有一小段时间框架无法判断最新的纹理帧尺寸是旧尺寸还是新尺寸；为规避此问题，框架会在调整 Android 视图大小之前"冻结"该纹理，并在确定尺寸正确的新帧已就绪后再解冻。

### rect

此图层的边界矩形。

### textureId

后端纹理的标识。
