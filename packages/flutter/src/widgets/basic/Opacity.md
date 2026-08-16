---
title: Opacity
slug: Opacity-class
---

一个使其子组件部分透明的组件。

这个类会将其子组件绘制到一个中间缓冲区中，然后再将子组件以部分透明的方式混合回场景中。

对于 0.0 和 1.0 以外的透明度值，这个类的开销相对较大，因为它需要将子组件绘制到一个中间缓冲区中。对于值 0.0，子组件根本不会被绘制。对于值 1.0，子组件会立即被绘制，不使用中间缓冲区。

默认背景透明的中间缓冲区的存在，可能会导致某些子组件的行为发生变化。例如，作为子组件的 [BackdropFilter] 将只能对该组件与背景子组件之间的内容应用滤镜，可能需要调整 [BackdropFilter.blendMode] 属性才能获得预期效果。

{@youtube 560 315 https://www.youtube.com/watch?v=9hltevOHQBw}

{@tool snippet}

本示例在 `_visible` 成员字段为 true 时显示一段 [Text]，为 false 时将其隐藏：

```dart
Opacity(
  opacity: _visible ? 1.0 : 0.0,
  child: const Text("Now you see me, now you don't!"),
)
```

{@end-tool}

这比按需在组件树中添加和移除子组件更高效。

## 不透明度动画的性能考虑

直接对 [Opacity] 组件做动画会导致该组件（及其可能的子树）在每一帧都重建，这样效率不高。可以考虑改用以下替代组件之一：

- [AnimatedOpacity]，它在内部使用动画来高效地实现不透明度动画。
- [FadeTransition]，它使用提供的动画来高效地实现不透明度动画。

## 透明图片

如果只需要将单个 [Image] 或 [Color] 以 0.0 到 1.0 之间的不透明度进行合成，直接使用它们（不借助 [Opacity] 组件）会快得多。

例如，`Container(color: Color.fromRGBO(255, 0, 0, 0.5))` 比 `Opacity(opacity: 0.5, child: Container(color: Colors.red))` 快得多。

{@tool snippet}

以下示例在不使用 [Opacity] 的情况下，绘制了一张不透明度为 0.5 的 [Image]：

```dart
Image.network(
  'https://raw.githubusercontent.com/flutter/assets-for-api-docs/main/packages/diagrams/assets/blend_mode_destination.jpeg',
  color: const Color.fromRGBO(255, 255, 255, 0.5),
  colorBlendMode: BlendMode.modulate
)
```

{@end-tool}

直接绘制带不透明度的 [Image] 或 [Color]，比在它们外面套一层 [Opacity] 更快，因为 [Opacity] 可能会将不透明度应用到一组组件上，因此会使用开销较大的离屏缓冲区。将内容绘制到离屏缓冲区中，还可能触发渲染目标切换，而这种切换在较旧的 GPU 上尤其缓慢。

## 命中测试

将 [opacity] 设为零并不能阻止对 [Opacity] 组件后代进行命中测试。这可能会让用户感到困惑：他们可能什么都看不到，却可能以为 [Opacity] 隐藏组件的那块界面区域是不可交互的。

对于某些像 [Flow] 这样只在绘制时才计算位置的组件，这实际上可能导致 bug（从异常的几何信息到抛出异常），因为当 [opacity] 为零时，[Opacity] 组件根本不会绘制这些组件。

为避免此类问题，通常建议在将 [opacity] 设为零时，同时使用一个 [IgnorePointer] 组件。这样可以阻止与该子树中任何子组件的交互。

另请参阅：

- [Visibility]，它能更高效地隐藏子组件（虽然效果不如这个组件精细，因为它只有可见或隐藏两种状态，而不允许使用小数不透明度值）。具体来说，[Visibility.maintain] 构造函数等价于使用取值为 `0.0` 或 `1.0` 的不透明度组件。
- [ShaderMask]，它可以为子组件应用更精细复杂的效果。
- [Transform]，它会在绘制时为其子组件应用任意的变换。
- [SliverOpacity]，该组件的 sliver 版本。

## 构造函数

### new

```dart
const Opacity({
  Key? key,
  required double opacity,
  bool alwaysIncludeSemantics = false,
  Widget? child,
})
```

创建一个使其子组件部分透明的组件。

[opacity] 参数必须在零到一之间（含两端）。

## 实例属性

### alwaysIncludeSemantics

是否始终包含子组件的语义信息。

默认为 false。

当为 true 时，无论不透明度如何设置，子组件的语义信息都会像该组件完全可见时一样被暴露出来。这在动画期间标签可能被隐藏、但原本仍应贡献相关语义的场景中很有用。

### opacity

用于缩放子组件 alpha 值的比例。

不透明度为一时完全不透明。不透明度为零时完全透明（即不可见）。

值为一和零时会走快速路径进行绘制。其他值则需要将子组件绘制到一个中间缓冲区中，开销较大。
