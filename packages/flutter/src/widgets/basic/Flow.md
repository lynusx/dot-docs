---
title: Flow
slug: Flow-class
---

一个根据 [FlowDelegate] 中的逻辑高效调整子组件大小和位置的组件。

{@youtube 560 315 https://www.youtube.com/watch?v=NG6pvXpnIso}

Flow 布局针对使用变换矩阵重新定位子组件进行了优化。

flow 容器的大小由委托的 [FlowDelegate.getSize] 函数独立于子组件确定。之后，各子组件根据 [FlowDelegate.getConstraintsForChild] 函数给出的约束独立确定各自的大小。

子组件不是在布局期间被定位，而是在绘制阶段使用 [FlowDelegate.paintChildren] 函数提供的矩阵、通过变换矩阵来定位的。通过仅仅_重新绘制_这个 flow（而不需要重新布局子组件），就能高效地重新定位子组件（与之相对，[Stack] 会在布局期间同时完成大小调整和定位）。

触发 flow 重绘最高效的方式，是给 [FlowDelegate] 的构造函数提供一个动画。flow 会监听这个动画，并在动画每次跳动（tick）时重绘，从而避免流水线中的构建和布局阶段。

{@tool dartpad}
本示例使用 [Flow] 组件创建了一个如上图所示的、随交互而展开和关闭的菜单。菜单中按钮的颜色会发生变化，以指示当前选中的是哪一个。

** See code in examples/api/lib/widgets/basic/flow.0.dart **
{@end-tool}

## 命中测试与隐藏的 [Flow] 组件

[Flow] 组件是在_绘制_阶段而不是_布局_阶段重新计算其子组件的位置（该位置会用于命中测试）的。

像 [Opacity] 这样的组件，在其子组件因不透明度为零而不可见时，会避免绘制这些子组件。

遗憾的是，这意味着如果用户尝试与隐藏区域交互（例如点击它），使用 [Opacity] 组件隐藏 [Flow] 组件会引发 bug。

这类 bug 表现为几何信息过期（点击命中的是与当前指定的 [FlowDelegate] 预期不同的组件），或者抛出异常（例如，如果上一次绘制 [Flow] 时指定的是另一组子组件）。

为避免这种情况，在用 [Opacity] 组件（或 [AnimatedOpacity] 之类）隐藏 [Flow] 组件时，明智的做法是同时使用 [IgnorePointer] 禁用该组件上的命中测试。无论如何，这通常都是个好建议，因为对不可见的组件进行命中测试往往会让用户感到困惑。

另请参阅：

- [Wrap]，它提供了一些其他框架称为"flow"的布局模型，除此之外与 [Flow] 并无关联。
- [Stack]，它相对于容器的边缘排列子组件。
- [CustomSingleChildLayout]，它使用一个委托来控制单个子组件的布局。
- [CustomMultiChildLayout]，它使用一个委托来定位多个子组件。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
Flow({
  Key? key,
  required FlowDelegate delegate,
  List<Widget> children = const <Widget>[],
  Clip clipBehavior = Clip.hardEdge,
})
```

创建一个 flow 布局。

将每个给定的子组件包裹在一个 [RepaintBoundary] 中，以避免在 flow 重绘时重新绘制子组件。

### unwrapped

```dart
const Flow.unwrapped({
  Key? key,
  required FlowDelegate delegate,
  List<Widget> children,
  Clip clipBehavior = Clip.hardEdge,
})
```

创建一个 flow 布局。

与默认构造函数不同，它不会将给定的子组件包裹在重绘边界（repaint boundary）中。适用于子组件绘制成本很低、或已经包含一个重绘边界的情况。

## 实例属性

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.hardEdge]。

### delegate

控制子组件变换矩阵的委托。
