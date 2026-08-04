---
title: TextBox
slug: TextBox-class
---

A rectangle enclosing a run of text.

This is similar to [Rect] but includes an inherent [TextDirection].

## 构造函数

### fromLTRBD

```dart
const TextBox.fromLTRBD(
  double left,
  double top,
  double right,
  double bottom,
  TextDirection direction,
)
```

Creates an object that describes a box containing text.

## 实例属性

### bottom
The bottom edge of the text box.

### direction
The direction in which text inside this box flows.

### end
no setter
The [right] edge of the box for left-to-right text; the [left] edge of the box for right-to-left text.

See also:

- [direction], which specifies the text direction.

### left
The left edge of the text box, irrespective of direction.

To get the leading edge (which may depend on the [direction]), consider [start].

### right
The right edge of the text box, irrespective of direction.

To get the trailing edge (which may depend on the [direction]), consider [end].

### start
no setter
The [left] edge of the box for left-to-right text; the [right] edge of the box for right-to-left text.

See also:

- [direction], which specifies the text direction.

### top
The top edge of the text box.

## 实例方法

### toRect

```dart
Rect toRect()
```

Returns a rect of the same size as this box.

