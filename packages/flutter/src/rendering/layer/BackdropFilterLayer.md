---
title: BackdropFilterLayer
slug: BackdropFilterLayer-class
---

一个组合图层（composited layer），用于为场景的现有内容应用滤镜。

## 构造函数

### new

```dart
BackdropFilterLayer({
  ui.ImageFilter? filter,
  BlendMode blendMode = BlendMode.srcOver,
})
```

创建一个背景滤镜图层。

在合成管线的合成阶段之前，[filter] 属性必须非空。

[blendMode] 属性默认为 [BlendMode.srcOver]。

## 实例属性

### backdropKey

no setter
标识此滤镜将应用到的 [BackdropGroup] 的背景键（backdrop key）。

背景键的默认值为 `null`，表示它不属于任何 [BackdropGroup]。

修改此属性后，必须显式地重新合成场景（详见 [Layer] 中的说明）。

### blendMode

no setter
将滤镜处理后的背景内容应用到背景表面时所使用的混合模式。

此属性的默认值为 [BlendMode.srcOver]。
{@macro flutter.widgets.BackdropFilter.blendMode}

修改此属性后，必须显式地重新合成场景（详见 [Layer] 中的说明）。

### filter

no setter
应用于场景现有内容的滤镜。

修改此属性后，必须显式地重新合成场景（详见 [Layer] 中的说明）。
