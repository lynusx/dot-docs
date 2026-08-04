---
title: ShapeBorderClipper
slug: ShapeBorderClipper-class
---

A [CustomClipper] that clips to the outer path of a [ShapeBorder].

## 构造函数

### new

```dart
const ShapeBorderClipper({
  required ShapeBorder shape,
  TextDirection? textDirection,
})
```

Creates a [ShapeBorder] clipper.

The [textDirection] argument must be provided non-null if [shape] has a text direction dependency (for example if it is expressed in terms of "start" and "end" instead of "left" and "right"). It may be null if the border will not need the text direction to paint itself.

## 实例属性

### shape
The shape border whose outer path this clipper clips to.

### textDirection
The text direction to use for getting the outer path for [shape].

[ShapeBorder]s can depend on the text direction (e.g having a "dent" towards the start of the shape).

## 实例方法

### getClip

```dart
Path getClip(Size size)
```

override
Returns the outer path of [shape] as the clip.

