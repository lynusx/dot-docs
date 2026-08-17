---
title: ClipPathLayer
slug: ClipPathLayer-class
---

一个组合图层（composite layer），使用路径裁剪其子节点。

调试时，将 [debugDisableClipLayers] 设为 true 会使此图层被跳过（直接替换为其子节点）。这有助于排查性能问题的成因。

## 构造函数

### new

```dart
ClipPathLayer({Path? clipPath, Clip clipBehavior = Clip.antiAlias})
```

创建一个基于路径裁剪的图层。

在合成管线的合成阶段之前，[clipPath] 和 [clipBehavior] 属性必须非空。

## 实例属性

### clipBehavior

no setter
{@macro flutter.rendering.ClipRectLayer.clipBehavior}

默认为 [Clip.antiAlias]。

### clipPath

no setter
在父级坐标系中用于裁剪的路径。

修改此属性后，必须显式地重新合成场景（详见 [Layer] 中的说明）。
