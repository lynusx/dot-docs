---
title: EdgeInsetsDirectional
slug: EdgeInsetsDirectional-class
---

An immutable set of offsets in each of the four cardinal directions, but whose horizontal components are dependent on the writing direction.

This can be used to indicate padding from the left in [TextDirection.ltr] text and padding from the right in [TextDirection.rtl] text without having to be aware of the current text direction.

See also:

- [EdgeInsets], a variant that uses physical labels (left and right instead of start and end).

## 构造函数

### all

```dart
const EdgeInsetsDirectional.all(double value)
```

Creates insets where all the offsets are `value`.

{@tool snippet}

Typical eight-pixel margin on all sides:

```dart
const EdgeInsetsDirectional.all(8.0)
```
{@end-tool}

### fromSTEB

```dart
const EdgeInsetsDirectional.fromSTEB(
  double start,
  double top,
  double end,
  double bottom,
)
```

Creates insets from offsets from the start, top, end, and bottom.

### only

```dart
const EdgeInsetsDirectional.only({
  double start = 0.0,
  double top = 0.0,
  double end = 0.0,
  double bottom = 0.0,
})
```

Creates insets with only the given values non-zero.

{@tool snippet}

A margin indent of 40 pixels on the leading side:

```dart
const EdgeInsetsDirectional.only(start: 40.0)
```
{@end-tool}

### symmetric

```dart
const EdgeInsetsDirectional.symmetric({
  double horizontal = 0.0,
  double vertical = 0.0,
})
```

Creates insets with symmetric vertical and horizontal offsets.

This is equivalent to [EdgeInsets.symmetric], since the inset is the same with either [TextDirection]. This constructor is just a convenience for type compatibility.

{@tool snippet}
Eight pixel margin above and below, no horizontal margins:

```dart
const EdgeInsetsDirectional.symmetric(vertical: 8.0)
```
{@end-tool}

## 静态属性

### zero
An [EdgeInsetsDirectional] with zero offsets in each direction.

Consider using [EdgeInsets.zero] instead, since that object has the same effect, but will be cheaper to [resolve].

## 静态方法

### lerp

```dart
EdgeInsetsDirectional? lerp(
  EdgeInsetsDirectional? a,
  EdgeInsetsDirectional? b,
  double t,
)
```

Linearly interpolate between two [EdgeInsetsDirectional].

If either is null, this function interpolates from [EdgeInsetsDirectional.zero].

To interpolate between two [EdgeInsetsGeometry] objects of arbitrary type (either [EdgeInsets] or [EdgeInsetsDirectional]), consider the [EdgeInsetsGeometry.lerp] static method.

{@macro dart.ui.shadow.lerp}

## 实例属性

### bottom
The offset from the bottom.

This value is passed through to [EdgeInsets.bottom] unmodified by the [resolve] method.

### end
The offset from the end side, the side on which the user ends reading text.

This value is normalized into an [EdgeInsets.left] or [EdgeInsets.right] value by the [resolve] method.

### flipped
override
no setter
An [EdgeInsetsDirectional] with [top] and [bottom] as well as [start] and [end] flipped.

### start
The offset from the start side, the side from which the user will start reading text.

This value is normalized into an [EdgeInsets.left] or [EdgeInsets.right] value by the [resolve] method.

### top
The offset from the top.

This value is passed through to [EdgeInsets.top] unmodified by the [resolve] method.

## 实例方法

### copyWith

```dart
EdgeInsetsDirectional copyWith({
  double? start,
  double? top,
  double? end,
  double? bottom,
})
```

Creates a copy of this EdgeInsetsDirectional but with the given fields replaced with the new values.

## 操作符

### %

```dart
EdgeInsetsDirectional operator %(double other)
```

override
Computes the remainder in each dimension by the given factor.

### *

```dart
EdgeInsetsDirectional operator *(double other)
```

override
Scales the [EdgeInsetsDirectional] object in each dimension by the given factor.

### +

```dart
EdgeInsetsDirectional operator +(EdgeInsetsDirectional other)
```

Returns the sum of two [EdgeInsetsDirectional] objects.

### -

```dart
EdgeInsetsDirectional operator -(EdgeInsetsDirectional other)
```

Returns the difference between two [EdgeInsetsDirectional] objects.

### -

```dart
EdgeInsetsDirectional operator -()
```

override
Returns the [EdgeInsetsDirectional] object with each dimension negated.

This is the same as multiplying the object by -1.0.

### /

```dart
EdgeInsetsDirectional operator /(double other)
```

override
Divides the [EdgeInsetsDirectional] object in each dimension by the given factor.

### ~/

```dart
EdgeInsetsDirectional operator ~/(double other)
```

override
Integer divides the [EdgeInsetsDirectional] object in each dimension by the given factor.

