---
title: DecoratedSliver
slug: DecoratedSliver-class
---

一个在其子组件绘制之前或之后绘制 [Decoration] 的 sliver 组件。

与 [DecoratedBox] 不同，该组件要求其子组件是一个 sliver，并且必须放置在需要 sliver 的组件中。

如果子 sliver 的 [SliverGeometry.scrollExtent] 是无限的，那么装饰只会绘制到底部 [SliverGeometry.cacheExtent] 处，此时需要确保底部边框不会蔓延到底部缓存区域的顶部之上。如果底部的圆角半径大于缓存区域的范围，就可能出现这种情况。

常与 [BoxDecoration] 搭配使用。

{@tool dartpad}
这个示例展示了一个在夜空中绘制月亮的径向渐变：

** See code in examples/api/lib/widgets/sliver/decorated_sliver.0.dart **
{@end-tool}

{@tool dartpad}
这个示例演示了 [CustomScrollView.clipBehavior] 如何影响一个带装饰的 sliver 的外观。

[Switch] 决定是否启用裁剪，[Slider] 用于调整窗口的高度。

** See code in examples/api/lib/widgets/sliver/decorated_sliver.1.dart **
{@end-tool}

该组件不会对其 [child] 应用任何额外的裁剪。要根据 [Decoration] 的形状裁剪子组件，可以考虑使用 [ClipPath] 组件。

另请参阅：

- [DecoratedBox]，该类适用于 RenderBox 组件的对应版本。
- [Decoration]，你可以继承它来为 [DecoratedSliver] 提供其他效果。
- [CustomPaint]，另一种从组件层绘制自定义效果的方式。

## 构造函数

### new

```dart
const DecoratedSliver({
  Key? key,
  required Decoration decoration,
  DecorationPosition position = DecorationPosition.background,
  Widget? sliver,
})
```

创建一个绘制 [Decoration] 的组件。

默认情况下，decoration 绘制在子组件后方。

## 实例属性

### decoration

要绘制的 decoration。

通常为 [BoxDecoration]。

### position

box decoration 应绘制在子组件的后方还是前方。
