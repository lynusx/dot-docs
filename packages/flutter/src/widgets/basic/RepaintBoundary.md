---
title: RepaintBoundary
slug: RepaintBoundary-class
---

一个为其子组件创建独立显示列表（display list）的组件。

{@youtube 560 315 https://www.youtube.com/watch?v=cVAGLDuc2xE}

该组件为其子组件创建一个独立的显示列表，如果子树的重绘时机与树中其余部分不同，这可以提升性能。

这很有用，因为即使关联的 [Widget] 实例没有发生变化或重建，[RenderObject.paint] 也可能被触发。只要有任何共享同一 [Layer] 的 [RenderObject] 被标记为脏（dirty）且需要绘制（参见 [RenderObject.markNeedsPaint]），[RenderObject] 就会重绘，比如祖先滚动、或祖先/后代产生动画时。

因此，通过显式或隐式使用 [RepaintBoundary]，将 [RenderObject.paint] 限制在渲染子树中实际发生视觉变化的部分，对于最小化冗余工作、提升应用性能至关重要。

当一个 [RenderObject] 通过 [RenderObject.markNeedsPaint] 被标记为需要绘制时，从它开始沿祖先链向上查找、直到（可能一路到达应用的根节点）第一个具有 [RenderObject.isRepaintBoundary] 的祖先 [RenderObject]，会被请求进行重绘。这个最近祖先的 [RenderObject.paint] 方法会导致它_所有_的后代 [RenderObject] 都在同一图层中重绘。

因此，无论是在沿渲染树向上传播 `markNeedsPaint` 标志时，还是在通过 [PaintingContext.paintChild] 沿渲染树向下遍历时，[RepaintBoundary] 都被用来出于性能考虑，策略性地将重绘限制在发生了视觉变化的渲染子树内。之所以能做到这一点，是因为 [RepaintBoundary] 组件会创建一个始终拥有 [Layer] 的 [RenderObject]，从而将祖先渲染对象与后代渲染对象解耦。

如果 [RepaintBoundary] 背后的渲染子树足够复杂、且在周围树频繁变化时保持静态，[RepaintBoundary] 还有一个附带效果，即可能向引擎提示应该进一步优化动画性能。在这些情况下，引擎可能会选择一次性付出代价，将该子树的像素值进行光栅化并缓存，以便今后 GPU 重新渲染得更快。

框架中的多个组件会插入 [RepaintBoundary] 组件，以标记应用中的自然分隔点。例如，Material Design 抽屉中的内容通常在抽屉打开和关闭期间不会发生变化，因此在过渡期间使用 [Drawer] 组件时，重绘会被自动限制在抽屉内部或外部的区域中。

另请参阅：

- [debugRepaintRainbowEnabled]，一个调试标志，有助于在运行中的应用中可视化监控渲染树的重绘情况。
- [debugProfilePaintsEnabled]，一个调试标志，用于在 Flutter DevTools 的时间线视图中显示渲染树的重绘情况。

## 构造函数

### new

```dart
const RepaintBoundary({Key? key, Widget? child})
```

创建一个隔离重绘的组件。

### wrap

```dart
RepaintBoundary.wrap(Widget child, int childIndex)
```

用一个 [RepaintBoundary] 包裹给定的子组件。

[RepaintBoundary] 的 key 要么来自该子组件自身的 key（如果该子组件的 key 非 null），要么来自给定的 `childIndex`。

## 静态方法

### wrapAll

```dart
List<RepaintBoundary> wrapAll(List<Widget> widgets)
```

用 [RepaintBoundary] 分别包裹每一个给定的子组件。

每个 [RepaintBoundary] 的 key 要么来自被包裹子组件自身的 key（如果该子组件的 key 非 null），要么来自被包裹子组件在列表中的索引。
