---
title: ClipRSuperellipseLayer
slug: ClipRSuperellipseLayer-class
---

一个组合图层（composite layer），使用圆角超椭圆（rounded superellipse）裁剪其子节点。

调试时，将 [debugDisableClipLayers] 设为 true 会使此图层被跳过（直接替换为其子节点）。这有助于排查性能问题的成因。

命中测试基于该圆角超椭圆的边界框进行。

## 构造函数

### new

```dart
ClipRSuperellipseLayer({
  RSuperellipse? clipRSuperellipse,
  Clip clipBehavior = Clip.antiAlias,
})
```

创建一个基于圆角矩形裁剪的图层。

在合成管线的合成阶段之前，[clipRSuperellipse] 和 [clipBehavior] 属性必须非空。

## 实例属性

### clipBehavior

no setter
{@macro flutter.rendering.ClipRectLayer.clipBehavior}

默认为 [Clip.antiAlias]。

### clipRSuperellipse

no setter
在父级坐标系中用于裁剪的圆角矩形。

修改此属性后，必须显式地重新合成场景（详见 [Layer] 中的说明）。
