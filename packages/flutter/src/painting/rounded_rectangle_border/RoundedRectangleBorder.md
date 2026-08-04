---
title: RoundedRectangleBorder
slug: RoundedRectangleBorder-class
---

A rectangular border with rounded corners.

Typically used with [ShapeDecoration] to draw a box with a rounded rectangle.

This shape can interpolate to and from [CircleBorder].

See also:

- [BorderSide], which is used to describe each side of the box.
- [Border], which, when used with [BoxDecoration], can also describe a rounded rectangle.
- [RoundedSuperellipseBorder], which uses a smoother shape similar to the one used in iOS design.

## 构造函数

### new

```dart
const RoundedRectangleBorder({
  BorderSide side,
  BorderRadiusGeometry borderRadius = BorderRadius.zero,
})
```

Creates a rounded rectangle border.

## 实例属性

### borderRadius
override
The radii for each corner.

## 实例方法

### copyWith

```dart
RoundedRectangleBorder copyWith({
  BorderSide? side,
  BorderRadiusGeometry? borderRadius,
})
```

override
Returns a copy of this RoundedRectangleBorder with the given fields replaced with the new values.

