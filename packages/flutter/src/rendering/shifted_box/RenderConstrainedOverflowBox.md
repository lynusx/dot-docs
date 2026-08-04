---
title: RenderConstrainedOverflowBox
slug: RenderConstrainedOverflowBox-class
---

A render object that imposes different constraints on its child than it gets from its parent, possibly allowing the child to overflow the parent.

A render overflow box proxies most functions in the render box protocol to its child, except that when laying out its child, it passes constraints based on the minWidth, maxWidth, minHeight, and maxHeight fields instead of just passing the parent's constraints in. Specifically, it overrides any of the equivalent fields on the constraints given by the parent with the constraints given by these fields for each such field that is not null. It then sizes itself based on the parent's constraints' maxWidth and maxHeight, ignoring the child's dimensions.

For example, if you wanted a box to always render 50 pixels high, regardless of where it was rendered, you would wrap it in a RenderConstrainedOverflowBox with minHeight and maxHeight set to 50.0. Generally speaking, to avoid confusing behavior around hit testing, a RenderConstrainedOverflowBox should usually be wrapped in a RenderClipRect.

The child is positioned according to [alignment]. To position a smaller child inside a larger parent, use [RenderPositionedBox] and [RenderConstrainedBox] rather than RenderConstrainedOverflowBox.

See also:

- [RenderConstraintsTransformBox] for a render object that applies an arbitrary transform to its constraints before sizing its child using the new constraints, treating any overflow as error.
- [RenderSizedOverflowBox], a render object that is a specific size but passes its original constraints through to its child, which it allows to overflow.

## 构造函数

### new

```dart
RenderConstrainedOverflowBox({
  RenderBox? child,
  double? minWidth,
  double? maxWidth,
  double? minHeight,
  double? maxHeight,
  OverflowBoxFit fit = OverflowBoxFit.max,
  AlignmentGeometry alignment,
  TextDirection? textDirection,
})
```

Creates a render object that lets its child overflow itself.

## 实例属性

### fit
no setter
The way to size the render object.

This only affects scenario when the child does not indeed overflow. If set to [OverflowBoxFit.deferToChild], the render object will size itself to match the size of its child within the constraints of its parent, or as small as the parent allows if no child is set. If set to [OverflowBoxFit.max] (the default), the render object will size itself to be as large as the parent allows.

### maxHeight
no setter
The maximum height constraint to give the child. Set this to null (the default) to use the constraint from the parent instead.

### maxWidth
no setter
The maximum width constraint to give the child. Set this to null (the default) to use the constraint from the parent instead.

### minHeight
no setter
The minimum height constraint to give the child. Set this to null (the default) to use the constraint from the parent instead.

### minWidth
no setter
The minimum width constraint to give the child. Set this to null (the default) to use the constraint from the parent instead.

