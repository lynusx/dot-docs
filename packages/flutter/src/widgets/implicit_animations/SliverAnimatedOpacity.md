---
title: SliverAnimatedOpacity
slug: SliverAnimatedOpacity-class
---

[SliverOpacity] 的动画版本，只要给定的透明度发生变化，就会在给定的时长内自动过渡 sliver 子组件的透明度。

对透明度执行动画的开销相对较大，因为它需要将 sliver 子组件绘制到一个中间缓冲区中。

下面是使用此组件效果的示意，使用了 [Curves.fastOutSlowIn] 作为 [curve]。

{@tool dartpad}
创建一个带有 [SliverFixedExtentList] 和 [FloatingActionButton] 的 [CustomScrollView]。按下按钮会对列表的透明度执行动画。

** See code in examples/api/lib/widgets/implicit_animations/sliver_animated_opacity.0.dart **
{@end-tool}

## 命中测试

将 [opacity] 设为零并不会阻止对 [SliverAnimatedOpacity] 组件后代进行的命中测试。这可能会让用户感到困惑：他们可能什么都看不到，却误以为 [SliverAnimatedOpacity] 隐藏组件的那片界面区域是不可交互的。

对于某些只在绘制时才计算自身位置的组件（例如 [Flow]），这实际上可能导致漏洞（从意外的几何形状到异常都有可能），因为当 [opacity] 动画达到零时，[SliverAnimatedOpacity] 组件根本不会绘制这些组件。

为避免此类问题，将 [opacity] 设为零时通常建议同时使用 [SliverIgnorePointer] 组件。这样可以在 [sliver] 正在动画消失时，阻止子树中任何子组件的交互。

另请参阅：

- [SliverFadeTransition]，此组件的显式动画版本，由调用方提供 [Animation] 而非内置生成。
- [AnimatedOpacity]，只要给定的透明度发生变化，就会在给定的时长内自动过渡 box 子组件的透明度。

## 构造函数

### new

```dart
const SliverAnimatedOpacity({
  Key? key,
  Widget? sliver,
  required double opacity,
  Curve curve,
  required Duration duration,
  VoidCallback? onEnd,
  bool alwaysIncludeSemantics = false,
})
```

创建一个以隐式方式对其透明度执行动画的组件。

[opacity] 参数必须介于零和一之间（含两端）。

## 实例属性

### alwaysIncludeSemantics

是否始终包含子组件的语义信息。

默认为 false。

为 true 时，无论透明度设置如何，sliver 子组件的语义信息都会像组件完全可见一样被公开。这在标签可能在动画过程中被隐藏、但原本会贡献相关语义的场景中很有用。

### opacity

目标透明度。

透明度为 1.0 表示完全不透明。透明度为 0.0 表示完全透明（即不可见）。

### sliver

树中此组件下方的 sliver。
