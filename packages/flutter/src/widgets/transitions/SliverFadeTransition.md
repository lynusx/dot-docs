---
title: SliverFadeTransition
slug: SliverFadeTransition-class
---

对 sliver 组件的不透明度做动画。

{@tool dartpad}
创建一个带有 [SliverFixedExtentList] 的 [CustomScrollView]，使用 [SliverFadeTransition] 让列表淡入淡出。

** See code in examples/api/lib/widgets/transitions/sliver_fade_transition.0.dart **
{@end-tool}

下图展示了 [FadeTransition] 组件（本组件对应的 [RenderBox] 版本）的效果，其 [opacity] 由设置为 [Curves.fastOutSlowIn] 的 [CurvedAnimation] 驱动：

{@animation 300 378 https://flutter.github.io/assets-for-api-docs/assets/widgets/fade_transition.mp4}

## 命中测试

将 [opacity] 设为零并不会阻止对 [SliverFadeTransition] 组件后代进行命中测试。这可能会让用户感到困惑——用户什么都看不到，却可能以为界面中 [SliverFadeTransition] 隐藏组件的那块区域是不可交互的。

对于某些组件（例如 [Flow]），它们只在绘制时才计算自身位置，因此这种情况实际上可能导致 bug（从意外的几何形状到异常都有可能），因为当 [opacity] 动画归零后，[SliverFadeTransition] 根本不会绘制这些组件。

为避免此类问题，通常建议将该组件与 [SliverIgnorePointer] 搭配使用，在 [opacity] 动画归零时启用 [SliverIgnorePointer]。这样可以在该 sliver 不可见时阻止子树中任何子组件的交互。出于性能考虑，在实现该逻辑时应注意，除了过渡发生的那一刻之外，不要重建相关组件（例如通过调用 [State.setState]）。

另请参阅：

- [SliverOpacity]：不会对不透明度的变化做动画。
- [FadeTransition]：本组件对应的 box 版本。

## 构造函数

### new

```dart
const SliverFadeTransition({
  Key? key,
  required Animation<double> opacity,
  bool alwaysIncludeSemantics = false,
  Widget? sliver,
})
```

创建一个不透明度过渡效果。

## 实例属性

### alwaysIncludeSemantics

是否始终包含 sliver 子组件的语义信息。

默认为 false。

当为 true 时，无论不透明度如何设置，sliver 子组件的语义信息都会像该组件完全可见一样被暴露出来。这在某些场景中很有用：动画过程中标签可能被隐藏，但本应贡献相关语义信息。

### opacity

控制 sliver 子组件不透明度的动画。

如果不透明度动画的当前值为 v，子组件将以 v 的不透明度进行绘制。例如，若 v 为 0.5，子组件会与其背景以 50% 的比例混合；同理，若 v 为 0.0，子组件将完全透明。
