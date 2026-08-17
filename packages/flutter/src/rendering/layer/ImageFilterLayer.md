---
title: ImageFilterLayer
slug: ImageFilterLayer-class
---

一个组合图层（composite layer），为其子节点应用 [ui.ImageFilter]。

## 构造函数

### new

```dart
ImageFilterLayer({ui.ImageFilter? imageFilter, Offset offset})
```

创建一个为其子节点应用 [ui.ImageFilter] 的图层。

在合成管线的合成阶段之前，[imageFilter] 属性必须非空。

## 实例属性

### imageFilter

no setter
应用于子节点的图像滤镜。

修改此属性后，必须显式地重新合成场景（详见 [Layer] 中的说明）。
