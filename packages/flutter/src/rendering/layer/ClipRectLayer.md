---
title: ClipRectLayer
slug: ClipRectLayer-class
---

一个组合图层（composite layer），使用矩形裁剪其子节点。

调试时，将 [debugDisableClipLayers] 设为 true 会使此图层被跳过（直接替换为其子节点）。这有助于排查性能问题的成因。

## 构造函数

### new

```dart
ClipRectLayer({Rect? clipRect, Clip clipBehavior = Clip.hardEdge})
```

创建一个基于矩形裁剪的图层。

在合成管线的合成阶段之前，[clipRect] 参数不能为空。

[clipBehavior] 参数不能为 [Clip.none]。

## 实例属性

### clipBehavior

no setter
{@template flutter.rendering.ClipRectLayer.clipBehavior}
控制如何进行裁剪。

不能设为 null 或 [Clip.none]。
{@endtemplate}

默认为 [Clip.hardEdge]。

### clipRect

no setter
在父级坐标系中用于裁剪的矩形。

修改此属性后，必须显式地重新合成场景（详见 [Layer] 中的说明）。
