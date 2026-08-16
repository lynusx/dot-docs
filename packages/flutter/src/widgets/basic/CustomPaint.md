---
title: CustomPaint
slug: CustomPaint-class
---

一个在绘制阶段提供画布以供绘图的组件。

需要绘制时，[CustomPaint] 首先让其 [painter] 在当前画布上绘制，然后绘制其子组件，绘制完子组件之后，再让其 [foregroundPainter] 进行绘制。画布的坐标系与 [CustomPaint] 对象的坐标系一致。painter 应当在一个从原点开始、覆盖给定大小区域的矩形内进行绘制。（如果 painter 在这个边界之外绘制，可能没有分配足够的内存来光栅化绘制指令，由此产生的行为是未定义的。）要强制在这些边界内绘制，可以考虑用 [ClipRect] 组件包裹这个 [CustomPaint]。

painter 通过继承 [CustomPainter] 来实现。

{@youtube 560 315 https://www.youtube.com/watch?v=kp14Y4uHpHs}

由于 custom paint 会在绘制期间调用其 painter，因此不能在回调中调用 `setState` 或 `markNeedsLayout`（本帧的布局已经完成）。

自定义 painter 通常会将自身大小调整为与其 [child] 一致。如果没有子组件，它们会尝试将自身调整为指定的 [size]，该值默认为 [Size.zero]。父组件[可能会对该尺寸施加约束](https://docs.flutter.dev/ui/layout/constraints)。

[isComplex] 和 [willChange] 属性是给合成器的栅格缓存（raster cache）提供的提示。

{@tool snippet}

本示例展示了如何将 [CustomPainter] 中所示的示例自定义 painter 用在 [CustomPaint] 组件中，为一段文字显示背景。

```dart
CustomPaint(
  painter: Sky(),
  child: const Center(
    child: Text(
      'Once upon a time...',
      style: TextStyle(
        fontSize: 40.0,
        fontWeight: FontWeight.w900,
        color: Color(0xFFFFFFFF),
      ),
    ),
  ),
)
```

{@end-tool}

另请参阅：

- [CustomPainter]，创建自定义 painter 时需要继承的类。
- [Canvas]，自定义 painter 用来绘制的类。

## 构造函数

### new

```dart
const CustomPaint({
  Key? key,
  CustomPainter? painter,
  CustomPainter? foregroundPainter,
  Size size = Size.zero,
  bool isComplex = false,
  bool willChange = false,
  Widget? child,
})
```

创建一个将绘制过程委托出去的组件。

## 实例属性

### foregroundPainter

在子组件之后进行绘制的 painter。

### isComplex

绘制内容是否复杂到值得进行缓存。

合成器包含一个栅格缓存，用于保存图层的位图，以避免在每一帧重复渲染这些图层的开销。如果未设置这个标志，合成器会应用自己的启发式规则来决定包含该组件的图层是否复杂到值得缓存。

如果 [painter] 和 [foregroundPainter] 都为 null，则不能将该标志设为 true，因为在这种情况下该标志会被忽略。

### painter

在子组件之前进行绘制的 painter。

### size

在没有子组件的情况下，考虑到布局约束，该 [CustomPaint] 应当追求的目标大小。

默认为 [Size.zero]。

如果存在子组件，该值会被忽略，转而使用子组件的大小。

### willChange

是否应告知栅格缓存，该绘制内容在下一帧很可能发生变化。

这个提示会告诉合成器不要缓存包含该组件的图层，因为该缓存今后不会被使用。如果未设置这个提示，合成器会应用自己的启发式规则来决定该图层今后是否很可能被复用。

如果 [painter] 和 [foregroundPainter] 都为 null，则不能将该标志设为 true，因为在这种情况下该标志会被忽略。
