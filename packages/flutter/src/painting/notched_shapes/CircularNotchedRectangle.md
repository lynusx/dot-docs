---
title: CircularNotchedRectangle
slug: CircularNotchedRectangle-class
---

A rectangle with a smooth circular notch.

See also:

- [CircleBorder], a [ShapeBorder] that describes a circle.

## 构造函数

### new

```dart
const CircularNotchedRectangle({bool inverted = false})
```

Creates a [CircularNotchedRectangle].

The same object can be used to create multiple shapes.

## 实例属性

### inverted
If [inverted] is true, the notch is placed at the bottom of the rectangle.

## 实例方法

### getOuterPath

```dart
Path getOuterPath(Rect host, Rect? guest)
```

override
Creates a [Path] that describes a rectangle with a smooth circular notch.

`host` is the bounding box for the returned shape. Conceptually this is the rectangle to which the notch will be applied.

`guest` is the bounding box of a circle that the notch accommodates. All points in the circle bounded by `guest` will be outside of the returned path.

The notch is curve that smoothly connects the host's top edge and the guest circle.

