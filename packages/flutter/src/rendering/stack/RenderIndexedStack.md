---
title: RenderIndexedStack
slug: RenderIndexedStack-class
---

Implements the same layout algorithm as RenderStack but only paints the child specified by index.

Although only one child is displayed, the cost of the layout algorithm is still O(N), like an ordinary stack.

## 构造函数

### new

```dart
RenderIndexedStack({
  List<RenderBox>? children,
  AlignmentGeometry alignment,
  TextDirection? textDirection,
  StackFit fit,
  Clip clipBehavior,
  int? index = 0,
})
```

Creates a stack render object that paints a single child.

If the [index] parameter is null, nothing is displayed.

## 实例属性

### index
no setter
The index of the child to show, null if nothing is to be displayed.

