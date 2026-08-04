---
title: ContinuousRectangleBorder
slug: ContinuousRectangleBorder-class
---

A rectangular border with smooth continuous transitions between the straight sides and the rounded corners.

{@tool snippet}
```dart
Widget build(BuildContext context) {
  return Material(
    shape: ContinuousRectangleBorder(
      borderRadius: BorderRadius.circular(28.0),
    ),
  );
}
```
{@end-tool}

See also:

- [RoundedRectangleBorder] Which creates rectangles with rounded corners, however its straight sides change into a rounded corner with a circular radius in a step function instead of gradually like the [ContinuousRectangleBorder].

## 构造函数

### new

```dart
const ContinuousRectangleBorder({
  BorderSide side,
  BorderRadiusGeometry borderRadius = BorderRadius.zero,
})
```

Creates a [ContinuousRectangleBorder].

## 实例属性

### borderRadius
The radius for each corner.

Negative radius values are clamped to 0.0 by [getInnerPath] and [getOuterPath].

