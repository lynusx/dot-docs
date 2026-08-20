---
title: InputBorder
slug: InputBorder-class
---

Defines the appearance of an [InputDecorator]'s border.

An input decorator's border is specified by [InputDecoration.border].

The border is drawn relative to the input decorator's "container" which is the optionally filled area above the decorator's helper, error, and counter.

Input border's are decorated with a line whose weight and color are defined by [borderSide]. The input decorator's renderer animates the input border's appearance in response to state changes, like gaining or losing the focus, by creating new copies of its input border with [copyWith].

See also:

- [UnderlineInputBorder], the default [InputDecorator] border which draws a horizontal line at the bottom of the input decorator's container.
- [OutlineInputBorder], an [InputDecorator] border which draws a rounded rectangle around the input decorator's container.
- [InputDecoration], which is used to configure an [InputDecorator].

## 构造函数

### new

```dart
const InputBorder({BorderSide borderSide = BorderSide.none})
```

Creates a border for an [InputDecorator].

Applications typically do not specify a [borderSide] parameter because the [InputDecorator] substitutes its own, using [copyWith], based on the current theme and [InputDecorator.isFocused].

## 静态属性

### none

No input border.

Use this value with [InputDecoration.border] to specify that no border should be drawn. The [InputDecoration.collapsed] constructor sets its border to this value.

## 实例属性

### borderSide

Defines the border line's color and weight.

The [InputDecorator] creates copies of its input border, using [copyWith], based on the current theme and [InputDecorator.isFocused].

### isOutline

no setter
True if this border will enclose the [InputDecorator]'s container.

This property affects the alignment of container's contents. For example when an input decorator is configured with an [OutlineInputBorder] its label is centered with its container.

## 实例方法

### copyWith

```dart
InputBorder copyWith({BorderSide? borderSide})
```

Creates a copy of this input border with the specified `borderSide`.

### paint

```dart
void paint(
  Canvas canvas,
  Rect rect, {
  double? gapStart,
  double gapExtent = 0.0,
  double gapPercentage = 0.0,
  TextDirection? textDirection,
})
```

override
Paint this input border on [canvas].

The [rect] parameter bounds the [InputDecorator]'s container.

The additional `gap` parameters reflect the state of the [InputDecorator]'s floating label. When an input decorator gains the focus, its label animates upwards, to make room for the input child. The [gapStart] and [gapExtent] parameters define a floating label width interval, and [gapPercentage] defines the animation's progress (0.0 to 1.0).
