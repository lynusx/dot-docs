---
title: RawMagnifier
slug: RawMagnifier-class
---

放大镜的通用基类。

{@tool dartpad}
该示例演示了放大镜是什么，以及如何使用它。

** 参见 examples/api/lib/widgets/magnifier/magnifier.0.dart 中的代码 **
{@end-tool}

{@template flutter.widgets.magnifier.intro}
这种放大镜适用于移动设备上的这类场景：用户的手指可能会遮住屏幕上正在进行精细操作的部分区域，例如在图片或文本上通过拖动手势控制一个很小的光标。
{@endtemplate}

放大镜可以方便地由 [MagnifierController] 管理，后者负责处理放大镜的显示与隐藏，并可选择配合入场/出场动画。

参见：

- [MagnifierController]：在 overlay 中处理放大镜的控制器。

## 构造函数

### new

```dart
const RawMagnifier({
  Key? key,
  Widget? child,
  MagnifierDecoration decoration = const MagnifierDecoration(),
  Clip clipBehavior = Clip.none,
  Offset focalPointOffset = Offset.zero,
  double magnificationScale = 1,
  required Size size,
})
```

构造一个 [RawMagnifier]。

默认情况下，该放大镜使用默认的 [MagnifierDecoration]（不绘制任何内容），焦点直接位于放大镜正下方，且不进行任何放大；这意味着一个默认的放大镜在肉眼看来会完全不可见——它绘制的内容与其原本所在位置的内容完全一致。

## 实例属性

### child

一个可选的组件，会被放置在 [RawMagnifier] 的镜片内部。

它会被放置在 [RawMagnifier] 之上，可用于为 [RawMagnifier] 着色，或绘制一个类似十字准星的界面。

### clipBehavior

是否以及如何裁剪渲染在镜片内部的那部分 [decoration]。

默认为 [Clip.none]。

参见 [decoration] 处的讨论。

### decoration

该放大镜的装饰。

它设置了镜片的形状，以及镜片投射的所有边框和阴影。默认情况下没有边框也没有阴影；结合默认为 1.0 的 [magnificationScale]，这会导致放大镜没有任何可见效果。

如果 [decoration] 的 [MagnifierDecoration.shadows] 使用了带偏移的阴影，或使用了会遮挡放大图像的 [BlurStyle]，可以考虑将 [clipBehavior] 设为 [Clip.hardEdge]（或类似值），以确保放大后的图像清晰可见。

### focalPointOffset

放大镜相对于 [RawMagnifier] 中心的偏移量。

{@template flutter.widgets.magnifier.offset}
例如，如果 [RawMagnifier] 的全局定位坐标为 Offset(100, 100)，且 [focalPointOffset] 为 Offset(-20, -20)，那么 [RawMagnifier] 会显示全局偏移坐标 (80, 80) 处的内容。

如果保持为 [Offset.zero]，[RawMagnifier] 会显示其正下方的内容。
{@endtemplate}

### magnificationScale

放大主体在镜片中被"放大"的程度。

默认值为 1.0，即不进行放大。

### size

放大镜的尺寸。

该尺寸不包含 [decoration] 带来的边框，仅包含放大镜本身的尺寸。
