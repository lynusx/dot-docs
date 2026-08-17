---
title: SliverLayoutDimensions
slug: SliverLayoutDimensions-class
---

关联 [RenderSliver] 在布局期间的各项维度。

由 [ListView.itemExtentBuilder] 和 [SliverVariedExtentList.itemExtentBuilder] 使用。

## 构造函数

### new

```dart
const SliverLayoutDimensions({
  required double scrollOffset,
  required double precedingScrollExtent,
  required double viewportMainAxisExtent,
  required double crossAxisExtent,
})
```

用指定的参数构造一个 [SliverLayoutDimensions]。

## 实例属性

### crossAxisExtent

交叉轴方向上的像素数。

对于垂直列表，这就是该 sliver 的宽度。

### precedingScrollExtent

{@macro flutter.rendering.SliverConstraints.precedingScrollExtent}

### scrollOffset

{@macro flutter.rendering.SliverConstraints.scrollOffset}

### viewportMainAxisExtent

视口在主轴方向上能够显示的像素数。

对于垂直列表，这就是该视口的高度。
