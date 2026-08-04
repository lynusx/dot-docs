---
title: AlignmentDirectional
slug: AlignmentDirectional-class
---

An offset that's expressed as a fraction of a [Size], but whose horizontal component is dependent on the writing direction.

This can be used to indicate an offset from the left in [TextDirection.ltr] text and an offset from the right in [TextDirection.rtl] text without having to be aware of the current text direction.

See also:

- [Alignment], a variant that is defined in physical terms (i.e. whose horizontal component does not depend on the text direction).

## 构造函数

### new

```dart
const AlignmentDirectional(double start, double y)
```

Creates a directional alignment.

## 静态属性

### bottomCenter
The center point along the bottom edge.

Consider using [Alignment.bottomCenter] instead, as it does not need to be [resolve]d to be used.

### bottomEnd
The bottom corner on the "end" side.

### bottomStart
The bottom corner on the "start" side.

### center
The center point, both horizontally and vertically.

Consider using [Alignment.center] instead, as it does not need to be [resolve]d to be used.

### centerEnd
The center point along the "end" edge.

### centerStart
The center point along the "start" edge.

### topCenter
The center point along the top edge.

Consider using [Alignment.topCenter] instead, as it does not need to be [resolve]d to be used.

### topEnd
The top corner on the "end" side.

### topStart
The top corner on the "start" side.

## 静态方法

### lerp

```dart
AlignmentDirectional? lerp(
  AlignmentDirectional? a,
  AlignmentDirectional? b,
  double t,
)
```

Linearly interpolate between two [AlignmentDirectional]s.

If either is null, this function interpolates from [AlignmentDirectional.center].

{@macro dart.ui.shadow.lerp}

## 实例属性

### start
The distance fraction in the horizontal direction.

A value of -1.0 corresponds to the edge on the "start" side, which is the left side in [TextDirection.ltr] contexts and the right side in [TextDirection.rtl] contexts. A value of 1.0 corresponds to the opposite edge, the "end" side. Values are not limited to that range; values less than -1.0 represent positions beyond the start edge, and values greater than 1.0 represent positions beyond the end edge.

This value is normalized into an [Alignment.x] value by the [resolve] method.

### y
The distance fraction in the vertical direction.

A value of -1.0 corresponds to the topmost edge. A value of 1.0 corresponds to the bottommost edge. Values are not limited to that range; values less than -1.0 represent positions above the top, and values greater than 1.0 represent positions below the bottom.

This value is passed through to [Alignment.y] unmodified by the [resolve] method.

## 操作符

### %

```dart
AlignmentDirectional operator %(double other)
```

override
Computes the remainder in each dimension by the given factor.

### *

```dart
AlignmentDirectional operator *(double other)
```

override
Scales the [AlignmentDirectional] in each dimension by the given factor.

### +

```dart
AlignmentDirectional operator +(AlignmentDirectional other)
```

Returns the sum of two [AlignmentDirectional]s.

### -

```dart
AlignmentDirectional operator -(AlignmentDirectional other)
```

Returns the difference between two [AlignmentDirectional]s.

### -

```dart
AlignmentDirectional operator -()
```

override
Returns the negation of the given [AlignmentDirectional].

### /

```dart
AlignmentDirectional operator /(double other)
```

override
Divides the [AlignmentDirectional] in each dimension by the given factor.

### ~/

```dart
AlignmentDirectional operator ~/(double other)
```

override
Integer divides the [AlignmentDirectional] in each dimension by the given factor.

