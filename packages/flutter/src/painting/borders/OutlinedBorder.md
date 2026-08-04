---
title: OutlinedBorder
slug: OutlinedBorder-class
---

A ShapeBorder that draws an outline with the width and color specified by [side].

## 构造函数

### new

```dart
const OutlinedBorder({BorderSide side = BorderSide.none})
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 静态方法

### lerp

```dart
OutlinedBorder? lerp(OutlinedBorder? a, OutlinedBorder? b, double t)
```

Linearly interpolates between two [OutlinedBorder]s.

This first tries the forward interpolation, by calling `b.lerpFrom(a, t)` and then `a.lerpTo(b, t)`. If both return null, this tries the same interpolation on the reversed timeline, by calling `b.lerpTo(a, 1.0 - t)` and then `a.lerpFrom(b, 1.0 - t)`. If all of these methods return null, this returns `a` before `t=0.5` and `b` after `t=0.5`.

{@macro dart.ui.shadow.lerp}

## 实例属性

### side
The border outline's color and weight.

If [side] is [BorderSide.none], which is the default, an outline is not drawn. Otherwise the outline is centered over the shape's boundary.

## 实例方法

### copyWith

```dart
OutlinedBorder copyWith({BorderSide? side})
```

Returns a copy of this OutlinedBorder that draws its outline with the specified [side], if [side] is non-null.

