---
title: Placeholder
slug: Placeholder-class
---

A widget that draws a box that represents where other widgets will one day be added.

This widget is useful during development to indicate that the interface is not yet complete.

By default, the placeholder is sized to fit its container. If the placeholder is in an unbounded space, it will size itself according to the given [fallbackWidth] and [fallbackHeight].

{@youtube 560 315 https://www.youtube.com/watch?v=LPe56fezmoo}

## 构造函数

### new

```dart
const Placeholder({
  Key? key,
  Color color = const Color(0xFF455A64),
  double strokeWidth = 2.0,
  double fallbackWidth = 400.0,
  double fallbackHeight = 400.0,
  Widget? child,
})
```

Creates a widget which draws a box.

## 实例属性

### child
The [child] contained by the placeholder box.

Defaults to null.

### color
The color to draw the placeholder box.

### fallbackHeight
The height to use when the placeholder is in a situation with an unbounded height.

See also:

- [fallbackWidth], the same but horizontally.

### fallbackWidth
The width to use when the placeholder is in a situation with an unbounded width.

See also:

- [fallbackHeight], the same but vertically.

### strokeWidth
The width of the lines in the placeholder box.

