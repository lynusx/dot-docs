---
title: DisplayCornerRadii
slug: DisplayCornerRadii-class
---

A set of radii for the four corners of the display.

This class represents the curvature of the display corners. The radii values are defined in physical pixels.

If a corner is square (not rounded), the radius is 0.0.

This is currently populated only on Android API 31+.

## 构造函数

### new

```dart
const DisplayCornerRadii({
  required double topLeft,
  required double topRight,
  required double bottomRight,
  required double bottomLeft,
})
```

Creates a [DisplayCornerRadii].

## 实例属性

### bottomLeft
The radius of the bottom-left corner of the display, in physical pixels.

### bottomRight
The radius of the bottom-right corner of the display, in physical pixels.

### topLeft
The radius of the top-left corner of the display, in physical pixels.

### topRight
The radius of the top-right corner of the display, in physical pixels.

