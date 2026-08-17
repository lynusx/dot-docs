---
title: RenderCustomPaint
slug: RenderCustomPaint-class
---

提供一个画布，用于在绘制阶段进行绘制。

当被要求进行绘制时，[RenderCustomPaint] 首先会让 [painter] 在当前画布上绘制，然后绘制其子组件，绘制完子组件后，再让 [foregroundPainter] 进行绘制。画布的坐标系与 [CustomPaint] 对象的坐标系一致。绘制器应在一个从原点开始、覆盖给定大小区域的矩形内进行绘制（如果绘制器在这些边界之外绘制，可能没有足够的内存来光栅化绘制命令，由此产生的行为是未定义的）。

绘制器通过继承或实现 [CustomPainter] 来实现。

由于自定义绘制会在绘制期间调用其绘制器，因此不能在回调中将树标记为需要重新布局（此帧的布局已经完成）。

自定义绘制器通常会根据其子组件调整自身大小。如果没有子组件，则会尝试将自身大小调整为 [preferredSize]，其默认值为 [Size.zero]。

另请参阅：

- [CustomPainter]，自定义绘制委托应继承的类。
- [Canvas]，提供给自定义绘制委托使用的 API。

## 构造函数

### new

```dart
RenderCustomPaint({
  CustomPainter? painter,
  CustomPainter? foregroundPainter,
  Size preferredSize = Size.zero,
  bool isComplex = false,
  bool willChange = false,
  RenderBox? child,
})
```

创建一个将绘制工作委托出去的渲染对象。

## 实例属性

### foregroundPainter

无 setter
前景自定义绘制委托。

如果此绘制器非 null，会被调用以在子组件之前绘制。

### foregroundPainter

设置一个新的前景自定义绘制委托。

如果新委托与之前的相同，则不执行任何操作。

如果新委托与之前的属于同一个类，则会调用新委托的 [CustomPainter.shouldRepaint]；如果结果为 true，则会调用该委托。

如果新委托与之前的属于不同的类，则会调用该委托。

如果新值为 null，则没有前景自定义绘制器。

### isComplex

是否提示应缓存此图层的绘制内容。

合成器包含一个光栅缓存，用于保存图层的位图，以避免每帧重复渲染这些图层的开销。如果未设置此标志，合成器将应用自己的启发式方法，来决定包含此渲染对象的图层是否足够复杂，值得进行缓存。

### painter

无 setter
背景自定义绘制委托。

如果此绘制器非 null，会被调用以在子组件之后（即背景）绘制。

### painter

设置一个新的背景自定义绘制委托。

如果新委托与之前的相同，则不执行任何操作。

如果新委托与之前的属于同一个类，则会调用新委托的 [CustomPainter.shouldRepaint]；如果结果为 true，则会调用该委托。

如果新委托与之前的属于不同的类，则会调用该委托。

如果新值为 null，则没有背景自定义绘制器。

### preferredSize

无 setter
在没有子组件的情况下，给定布局约束时，此 [RenderCustomPaint] 应达到的目标大小。

默认为 [Size.zero]。

如果存在子组件，此值会被忽略，转而使用子组件的大小。

### willChange

是否应告知光栅缓存，此绘制内容在下一帧很可能会发生变化。

此提示会告诉合成器不要缓存包含此渲染对象的图层，因为该缓存今后不会被使用。如果未设置此提示，合成器将应用自己的启发式方法，来决定此图层今后是否可能被复用。
