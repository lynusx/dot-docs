---
title: RenderFlow
slug: RenderFlow-class
---

实现流式布局（flow layout）算法。

流式布局针对使用变换矩阵重新定位子组件的场景进行了优化。

流式容器的尺寸由委托的 [FlowDelegate.getSize] 函数独立于子组件确定。随后，子组件根据 [FlowDelegate.getConstraintsForChild] 函数给出的约束，各自独立地确定尺寸。

子组件的定位不是在布局阶段完成的，而是在绘制阶段使用 [FlowDelegate.paintChildren] 函数提供的矩阵、通过变换矩阵完成的。因此，只需重新绘制该流式布局即可高效地重新定位子组件，而无需经过布局阶段。

触发流式布局重绘最高效的方式，是在构造 [FlowDelegate] 时提供 repaint 参数。该流式布局会监听此动画，并在动画每次推进（tick）时重新绘制，从而同时避开管线的构建阶段和布局阶段。

另请参阅：

- [FlowDelegate]
- [RenderStack]

## 构造函数

### new

```dart
RenderFlow({
  List<RenderBox>? children,
  required FlowDelegate delegate,
  Clip clipBehavior = Clip.hardEdge,
})
```

为流式布局创建一个渲染对象。

为获得最佳性能，可以考虑使用 [isRepaintBoundary] 返回 true 的子组件。

## 实例属性

### clipBehavior

无设置器
{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.hardEdge]。

### delegate

无设置器
控制子组件变换矩阵的委托。

### delegate

当委托被替换为一个与旧委托 runtimeType 相同的新委托时，此对象会调用新委托的 [FlowDelegate.shouldRelayout] 和 [FlowDelegate.shouldRepaint] 函数，以判断新委托是否需要此对象更新其布局或绘制。
