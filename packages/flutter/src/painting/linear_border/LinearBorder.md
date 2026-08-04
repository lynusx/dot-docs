---
title: LinearBorder
slug: LinearBorder-class
---

An [OutlinedBorder] like [BoxBorder] that allows one to define a rectangular (box) border in terms of zero to four [LinearBorderEdge]s, each of which is rendered as a single line.

The color and width of each line are defined by [side]. When [LinearBorder] is used with a class whose border sides and shape are defined by a [ButtonStyle], then a non-null [ButtonStyle.side] will override the one specified here. For example the [LinearBorder] in the [TextButton] example below adds a red underline to the button. This is because TextButton's `side` parameter overrides the `side` property of its [ButtonStyle.shape].

```dart
 TextButton(
   style: TextButton.styleFrom(
     side: const BorderSide(color: Colors.red),
     shape: const LinearBorder(
       side: BorderSide(color: Colors.blue),
       bottom: LinearBorderEdge(),
     ),
   ),
   onPressed: () { },
   child: const Text('Red LinearBorder'),
 )
```

This class resolves itself against the current [TextDirection] (see [Directionality]). Start and end values resolve to left and right for [TextDirection.ltr] and to right and left for [TextDirection.rtl].

Convenience constructors are included for the common case where just one edge is specified: [LinearBorder.start], [LinearBorder.end], [LinearBorder.top], [LinearBorder.bottom].

{@tool dartpad}
This example shows how to draw different kinds of [LinearBorder]s.

** See code in examples/api/lib/painting/linear_border/linear_border.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const LinearBorder({
  BorderSide side,
  LinearBorderEdge? start,
  LinearBorderEdge? end,
  LinearBorderEdge? top,
  LinearBorderEdge? bottom,
})
```

Creates a rectangular box border that's rendered as zero to four lines.

### bottom

```dart
LinearBorder.bottom({
  BorderSide side,
  double alignment = 0.0,
  double size = 1.0,
})
```

Creates a rectangular box border with an edge on the bottom.

### end

```dart
LinearBorder.end({
  BorderSide side,
  double alignment = 0.0,
  double size = 1.0,
})
```

Creates a rectangular box border with an edge on the right for [TextDirection.ltr] or on the left for [TextDirection.rtl].

### start

```dart
LinearBorder.start({
  BorderSide side,
  double alignment = 0.0,
  double size = 1.0,
})
```

Creates a rectangular box border with an edge on the left for [TextDirection.ltr] or on the right for [TextDirection.rtl].

### top

```dart
LinearBorder.top({
  BorderSide side,
  double alignment = 0.0,
  double size = 1.0,
})
```

Creates a rectangular box border with an edge on the top.

## 静态属性

### none
No border.

## 实例属性

### bottom
Defines the bottom edge.

### end
Defines the right edge for [TextDirection.ltr] or the left for [TextDirection.rtl].

### start
Defines the left edge for [TextDirection.ltr] or the right for [TextDirection.rtl].

### top
Defines the top edge.

## 实例方法

### copyWith

```dart
LinearBorder copyWith({
  BorderSide? side,
  LinearBorderEdge? start,
  LinearBorderEdge? end,
  LinearBorderEdge? top,
  LinearBorderEdge? bottom,
})
```

override
Returns a copy of this LinearBorder with the given fields replaced with the new values.

