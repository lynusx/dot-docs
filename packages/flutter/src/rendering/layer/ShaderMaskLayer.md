---
title: ShaderMaskLayer
slug: ShaderMaskLayer-class
---

一个将着色器应用于其子级的组合图层。

该着色器仅在给定的 [maskRect] 内应用。着色器本身以 [maskRect] 的左上角作为原点。

[maskRect] 不影响任何子图层的位置。

## 构造函数

### new

```dart
ShaderMaskLayer({Shader? shader, Rect? maskRect, BlendMode? blendMode})
```

创建一个着色器蒙版图层。

在流水线的合成阶段之前，[shader]、[maskRect] 和 [blendMode] 属性都不能为 null。

## 实例属性

### blendMode

no setter
将着色器与子级混合时使用的混合模式。

此属性发生变化后，必须显式地重新合成场景（如 [Layer] 中所述）。

### maskRect

no setter
着色器的位置和尺寸。

[shader] 只会在此矩形内渲染，以该矩形的左上角作为原点。

此属性发生变化后，必须显式地重新合成场景（如 [Layer] 中所述）。

### shader

no setter
应用于子级的着色器。

该着色器的原点（例如 [ui.Gradient.linear] 的 `from` 和 `to` 参数所使用坐标系的原点）位于 [maskRect] 的左上角。

此属性发生变化后，必须显式地重新合成场景（如 [Layer] 中所述）。

另请参阅：

- [ui.Gradient] 和 [ui.ImageShader]，两种可用的着色器类型。
