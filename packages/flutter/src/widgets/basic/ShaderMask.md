---
title: ShaderMask
slug: ShaderMask-class
---

一个将 [Shader] 生成的遮罩应用到其子组件的组件。

例如，[ShaderMask] 可以使用 [RadialGradient] 遮罩，让子组件的边缘逐渐淡出。

{@youtube 560 315 https://www.youtube.com/watch?v=7sUL66pTQ7Q}

{@tool snippet}

这个示例让文字看起来像是着火了：

```dart
ShaderMask(
  shaderCallback: (Rect bounds) {
    return RadialGradient(
      center: Alignment.topLeft,
      radius: 1.0,
      colors: <Color>[Colors.yellow, Colors.deepOrange.shade900],
      tileMode: TileMode.mirror,
    ).createShader(bounds);
  },
  child: const Text(
    "I'm burning the memories",
    style: TextStyle(color: Colors.white),
  ),
)
```

{@end-tool}

另请参阅：

- [Opacity]，可以为子组件应用统一的透明度效果。
- [CustomPaint]，可以让你直接在画布上绘制。
- [DecoratedBox]，装饰子组件的另一种方式。
- [BackdropFilter]，为背景应用图像滤镜。

## 构造函数

### new

```dart
const ShaderMask({
  Key? key,
  required ShaderCallback shaderCallback,
  BlendMode blendMode = BlendMode.modulate,
  Widget? child,
})
```

创建一个将 [Shader] 生成的遮罩应用到其子组件的组件。

## 实例属性

### blendMode

应用遮罩到子组件时使用的 [BlendMode]。

默认值 [BlendMode.modulate] 适用于为子组件应用 alpha 混合。也可以使用其他混合模式来创建其他效果。

### shaderCallback

调用此回调以创建生成遮罩的 [dart:ui.Shader]。

调用该着色器回调时会传入子组件的当前尺寸，以便它能根据子组件的尺寸和位置来定制着色器。

通常会使用 [LinearGradient]、[RadialGradient] 或 [SweepGradient] 来创建 [dart:ui.Shader]，不过也可以使用 [dart:ui.ImageShader] 类。
