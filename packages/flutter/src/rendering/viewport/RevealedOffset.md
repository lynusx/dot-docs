---
title: RevealedOffset
slug: RevealedOffset-class
---

[RenderAbstractViewport.getOffsetToReveal] 的返回值。

它指出了在视口中显示某个元素所需的 [offset]，以及该元素在该 [offset] 下于视口中所处的 [rect] 位置。

## 构造函数

### new

```dart
const RevealedOffset({required double offset, required Rect rect})
```

实例化 [RenderAbstractViewport.getOffsetToReveal] 的返回值。

## 静态方法

### clampOffset

```dart
RevealedOffset? clampOffset({
  required RevealedOffset leadingEdgeOffset,
  required RevealedOffset trailingEdgeOffset,
  required double currentOffset,
})
```

在考虑被显示的 [RenderObject] 的尺寸及其已可见部分的情况下，确定应使用所提供的视口前缘还是后缘（均以 [RevealedOffset] 形式给出）来供 [RenderViewportBase.showInViewport] 使用。

同时也被 [RenderTwoDimensionalViewport.showInViewport] 用于水平和垂直两个 [Axis]。

如果目标 [RenderObject] 已完全可见，则返回 null。

## 实例属性

### offset

供视口用于在视口中显示特定元素的偏移量。

另请参阅：

- [RenderAbstractViewport.getOffsetToReveal]，为特定元素计算此值。

### rect

如果视口的偏移量被设为 [offset]，待显示元素在视口外部坐标系中所处的 [Rect]。

视口通常有两套坐标系，并在两者之间充当适配器：

内部坐标系的原点位于在视口内部移动的内容的左上角。当视口偏移量变化时，此坐标系的原点通常会相对于视口前缘移动。

外部坐标系的原点位于视口可见部分的左上角。无论当前视口偏移量为何，此原点始终保持在同一位置。

换句话说：如果视口的偏移量被设为 [offset]，[rect] 描述了待显示元素相对于视口可见部分左上角所处的位置。

另请参阅：

- [RenderAbstractViewport.getOffsetToReveal]，为特定元素计算此值。
