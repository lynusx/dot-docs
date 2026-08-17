---
title: RenderShaderMask
slug: RenderShaderMask-class
---

对其子组件应用由 [Shader] 生成的遮罩。

例如，[RenderShaderMask] 可以通过使用 [ui.Gradient.linear] 遮罩，实现子组件边缘逐渐淡出的效果。

## 构造函数

### new

```dart
RenderShaderMask({
  RenderBox? child,
  required ShaderCallback shaderCallback,
  BlendMode blendMode = BlendMode.modulate,
})
```

创建一个对其子组件应用由 [Shader] 生成的遮罩的渲染对象。

## 实例属性

### blendMode

无设置器
将着色器应用到子组件时使用的 [BlendMode]。

默认值 [BlendMode.modulate] 适用于对子组件应用 alpha 混合。其他混合模式可用于创造其他效果。

### shaderCallback

无设置器
用于创建生成遮罩的 [Shader] 的回调。

调用此着色器回调时会传入子组件的当前尺寸，以便根据子组件的尺寸和位置定制着色器。

由 [RenderShaderMask] 调用时，该矩形总是位于原点处。
