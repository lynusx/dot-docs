---
title: ColorFilterLayer
slug: ColorFilterLayer-class
---

一个组合图层（composite layer），为其子节点应用 [ColorFilter]。

## 构造函数

### new

```dart
ColorFilterLayer({ColorFilter? colorFilter})
```

创建一个为其子节点应用 [ColorFilter] 的图层。

在合成管线的合成阶段之前，[colorFilter] 属性必须非空。

## 实例属性

### colorFilter

no setter
应用于子节点的颜色滤镜。

修改此属性后，必须显式地重新合成场景（详见 [Layer] 中的说明）。
