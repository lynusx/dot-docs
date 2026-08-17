---
title: PictureLayer
slug: PictureLayer-class
---

一个包含 [ui.Picture] 的组合图层。

图片图层始终是图层树中的叶子节点。它们还负责释放其所持有的 [ui.Picture] 对象。这通常在其父节点以及所有参与绘制该图片的 [RenderObject] 都已被释放时完成。

## 构造函数

### new

```dart
PictureLayer(Rect canvasBounds)
```

为图层树创建一个叶子图层。

## 实例属性

### canvasBounds

绘制此图层 [picture] 时所用画布的边界。

这仅供参考。它会包含在 [debugDumpLayerTree] 转储的信息中（在控制台使用 "flutter run" 时，可通过按 "L" 触发），有助于调试为何某些绘制命令被剔除。

### isComplexHint

no setter
提示此图层中的绘制内容较为复杂，适合进行缓存。

如果未设置此提示，合成器会应用自己的启发式规则来判断此图层是否复杂到值得缓存。

此属性发生变化后，必须显式地重新合成场景（如 [Layer] 中所述）。

### picture

no setter
为此图层记录的图片。

该图片的坐标系与此图层的坐标系一致。

此属性发生变化后，必须显式地重新合成场景（如 [Layer] 中所述）。

### willChangeHint

no setter
提示此图层中的绘制内容在下一帧很可能会发生变化。

此提示会告知合成器不要缓存此图层，因为该缓存今后不会被使用。如果未设置此提示，合成器会应用自己的启发式规则来判断此图层今后是否可能被复用。

此属性发生变化后，必须显式地重新合成场景（如 [Layer] 中所述）。
