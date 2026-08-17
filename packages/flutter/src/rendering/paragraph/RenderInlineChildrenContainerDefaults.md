---
title: RenderInlineChildrenContainerDefaults
slug: RenderInlineChildrenContainerDefaults-mixin
---

一个 mixin，为由 [ContainerRenderObjectMixin] mixin 管理内联内容子级的文本类 [RenderBox]（例如 [RenderParagraph] 和 [RenderEditable]）提供有用的默认行为。

此 mixin 假设由 [ContainerRenderObjectMixin] mixin 管理的每个子级都对应一个 [PlaceholderSpan]，并且它们按文本的逻辑顺序组织（即用户阅读文本时遇到每个 [PlaceholderSpan] 的顺序）。

要在 [RenderBox] 类中使用此 mixin：

- 在 `performLayout` 和 `computeDryLayout` 的实现中，以及在计算固有尺寸期间，调用 [layoutInlineChildren]，以 `PlaceholderDimensions` 组成的 `List` 形式获取内联组件的尺寸信息。确定内联组件的定位（这通常由 [TextPainter] 使用其换行算法完成）。

- 使用内联组件的定位信息调用 [positionInlineChildren]。

- 实现 [RenderBox.applyPaintTransform]，可选择性地借助 [defaultApplyPaintTransform] 实现。

- 在 [RenderBox.paint] 中调用 [paintInlineChildren] 来绘制内联组件。

- 在 [RenderBox.hitTestChildren] 中调用 [hitTestInlineChildren] 来对内联组件进行命中测试。

另请参阅：

- [WidgetSpan.extractFromInlineSpan]，一个用于从 [InlineSpan] 树中提取 [WidgetSpan] 的辅助函数。

## 实例方法

### defaultApplyPaintTransform

```dart
void defaultApplyPaintTransform(RenderBox child, Matrix4 transform)
```

将绘制给定子级时应应用的变换，应用到给定的矩阵上。

对于 [TextParentData.offset] 为 null 的渲染子级，会将 `transform` 清零，以表明它们不可见，因此不应被绘制。

### hitTestInlineChildren

```dart
bool hitTestInlineChildren(BoxHitTestResult result, Offset position)
```

对每个内联子级执行命中测试。

对于 [TextParentData.offset] 为 null 的渲染子级，此方法会跳过它们。

### layoutInlineChildren

```dart
List<PlaceholderDimensions> layoutInlineChildren(
  double maxWidth,
  ChildLayouter layoutChild,
  ChildBaselineGetter getChildBaseline,
)
```

使用 `maxWidth` 约束计算每个内联子级的布局。

返回一个 [PlaceholderDimensions] 列表，表示由 [ContainerRenderObjectMixin] mixin 管理的每个子级的布局结果。

`getChildBaseline` 参数与 `layoutChild` 参数必须保持一致：如果 `layoutChild` 在计算子级尺寸时不修改该子级的实际布局，那么 `getChildBaseline` 也必须是"干运行"（dry）的，反之亦然。

由于此方法不会对内联子级施加最大高度约束，某些子级的高度可能会超过此 [RenderBox]。

另请参阅：

- [TextPainter.setPlaceholderDimensions]，通常将此方法的布局结果作为输入的方法。

### paintInlineChildren

```dart
void paintInlineChildren(PaintingContext context, Offset offset)
```

绘制每个内联子级。

对于 [TextParentData.offset] 为 null 的渲染子级，此方法会跳过它们。

### positionInlineChildren

```dart
void positionInlineChildren(List<ui.TextBox> boxes)
```

根据 `boxes` 列表中提供的坐标为每个内联子级定位。

`boxes` 列表必须按逻辑顺序排列，即用户阅读文本时遇到每个子级的顺序。通常该列表的长度等于 [childCount]，但当部分子级因省略而被略去时，其长度可能小于 [childCount]。它永远不会超过 [childCount]。

另请参阅：

- [TextPainter.inlinePlaceholderBoxes]，可用于获取输入 `boxes` 的方法。
