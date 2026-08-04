---
title: RoundedSuperellipseBorder
slug: RoundedSuperellipseBorder-class
---

A rectangular border with rounded corners following the shape of an [RSuperellipse].

Typically used with [ShapeDecoration] to draw a box that mimics the rounded rectangle style commonly seen in iOS design.

{@tool dartpad}
This interactive example demonstrates the use of [RoundedSuperellipseBorder].

Toggle the switch at the top to compare [RoundedSuperellipseBorder] with the traditional [RoundedRectangleBorder] and observe their subtle visual differences.

Use the sliders below to adjust the border's thickness and radius to explore its behavior in real-time.

** See code in examples/api/lib/painting/rounded_superellipse_border/rounded_superellipse_border.0.dart **
{@end-tool}

See also:

- [RSuperellipse], which defines the shape.
- [RoundedRectangleBorder], which uses the traditional [RRect] shape.

## 构造函数

### new

```dart
const RoundedSuperellipseBorder({
  BorderSide side,
  BorderRadiusGeometry? borderRadius,
})
```

Creates a rounded rectangle border.

If `borderRadius` is not specified or null, it defaults to [BorderRadius.zero].

## 实例属性

### borderRadius
override
The radii for each corner.

## 实例方法

### copyWith

```dart
RoundedSuperellipseBorder copyWith({
  BorderSide? side,
  BorderRadiusGeometry? borderRadius,
})
```

override
Returns a copy of this RoundedSuperellipseBorder with the given fields replaced with the new values.

