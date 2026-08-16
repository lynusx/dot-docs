---
title: SliverFloatingHeader
slug: SliverFloatingHeader-class
---

一个在用户向前滚动时显示其 [child]、在用户向后滚动时将其隐藏的 sliver。

对于这种相对狭窄的使用场景，此 sliver 比通用的 [SliverPersistentHeader] 更为可取，因为无需创建 [SliverPersistentHeaderDelegate]，也无需预先确定 header 的尺寸。

{@tool dartpad}
此示例展示了如何创建一个 SliverFloatingHeader。

** See code in examples/api/lib/widgets/sliver/sliver_floating_header.0.dart **
{@end-tool}

另请参阅：

- [PinnedHeaderSliver]——只是将 header 固定在 [CustomScrollView] 顶部。
- [SliverResizingHeader]——同样将 header 固定在 [CustomScrollView] 顶部，但会随滚动在其最小和最大范围之间调整 header 的尺寸。
- [SliverPersistentHeader]——一个通用 header，可配置为固定（pinned）、可调整尺寸（resizing）或浮动（floating）header。

## 构造函数

### new

```dart
const SliverFloatingHeader({
  Key? key,
  AnimationStyle? animationStyle,
  FloatingHeaderSnapMode? snapMode,
  required Widget child,
})
```

创建一个浮动 header sliver，当用户向前滚动时以动画形式进入视图，当用户开始向相反方向滚动时消失。

## 实例属性

### animationStyle

非空属性会覆盖后续 header 动画的默认时长（300ms）和曲线（Curves.easeInOut）。

reverse duration 和 curve 应用于隐藏 header 的动画。

### child

此 sliver 所包含的组件。

### snapMode

指定当用户滚动手势结束时，一个部分可见的 [SliverFloatingHeader] 应如何以动画形式进入视图。

默认为 [FloatingHeaderSnapMode.overlay]。此参数不会修改正在进行中的动画，只影响后续的动画。
