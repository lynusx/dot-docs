---
title: RenderPositionedBox
slug: RenderPositionedBox-class
---

Positions its child using an [AlignmentGeometry].

For example, to align a box at the bottom right, you would pass this box a tight constraint that is bigger than the child's natural size, with an alignment of [Alignment.bottomRight].

By default, sizes to be as big as possible in both axes. If either axis is unconstrained, then in that direction it will be sized to fit the child's dimensions. Using widthFactor and heightFactor you can force this latter behavior in all cases.

## 构造函数

### new

```dart
RenderPositionedBox({
  RenderBox? child,
  double? widthFactor,
  double? heightFactor,
  AlignmentGeometry alignment,
  TextDirection? textDirection,
})
```

Creates a render object that positions its child.

## 实例属性

### heightFactor
no setter
If non-null, sets its height to the child's height multiplied by this factor.

Can be both greater and less than 1.0 but must be positive.

### widthFactor
no setter
If non-null, sets its width to the child's width multiplied by this factor.

Can be both greater and less than 1.0 but must be positive.

