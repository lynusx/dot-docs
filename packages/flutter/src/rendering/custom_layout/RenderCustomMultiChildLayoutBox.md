---
title: RenderCustomMultiChildLayoutBox
slug: RenderCustomMultiChildLayoutBox-class
---

Defers the layout of multiple children to a delegate.

The delegate can determine the layout constraints for each child and can decide where to position each child. The delegate can also determine the size of the parent, but the size of the parent cannot depend on the sizes of the children.

## 构造函数

### new

```dart
RenderCustomMultiChildLayoutBox({
  List<RenderBox>? children,
  required MultiChildLayoutDelegate delegate,
})
```

Creates a render object that customizes the layout of multiple children.

## 实例属性

### delegate
no setter
The delegate that controls the layout of the children.

