---
title: Positioned
slug: Positioned-class
---

A widget that controls where a child of a [Stack] is positioned.

A [Positioned] widget must be a descendant of a [Stack], and the path from the [Positioned] widget to its enclosing [Stack] must contain only [StatelessWidget]s or [StatefulWidget]s (not other kinds of widgets, like [RenderObjectWidget]s).

{@youtube 560 315 https://www.youtube.com/watch?v=EgtPleVwxBQ}

If a widget is wrapped in a [Positioned], then it is a _positioned_ widget in its [Stack]. If the [top] property is non-null, the top edge of this child will be positioned [top] layout units from the top of the stack widget. The [right], [bottom], and [left] properties work analogously.

If both the [top] and [bottom] properties are non-null, then the child will be forced to have exactly the height required to satisfy both constraints. Similarly, setting the [right] and [left] properties to non-null values will force the child to have a particular width. Alternatively the [width] and [height] properties can be used to give the dimensions, with one corresponding position property (e.g. [top] and [height]).

If all three values on a particular axis are null, then the [Stack.alignment] property is used to position the child.

If all six values are null, the child is a non-positioned child. The [Stack] uses only the non-positioned children to size itself.

See also:

- [AnimatedPositioned], which automatically transitions the child's position over a given duration whenever the given position changes.
- [PositionedTransition], which takes a provided [Animation] to transition changes in the child's position over a given duration.
- [PositionedDirectional], which adapts to the ambient [Directionality].

## 构造函数

### new

```dart
const Positioned({
  Key? key,
  double? left,
  double? top,
  double? right,
  double? bottom,
  double? width,
  double? height,
  required Widget child,
})
```

Creates a widget that controls where a child of a [Stack] is positioned.

Only two out of the three horizontal values ([left], [right], [width]), and only two out of the three vertical values ([top], [bottom], [height]), can be set. In each case, at least one of the three must be null.

See also:

- [Positioned.directional], which specifies the widget's horizontal position using `start` and `end` rather than `left` and `right`.
- [PositionedDirectional], which is similar to [Positioned.directional] but adapts to the ambient [Directionality].

### directional

```dart
Positioned.directional({
  Key? key,
  required TextDirection textDirection,
  double? start,
  double? top,
  double? end,
  double? bottom,
  double? width,
  double? height,
  required Widget child,
})
```

Creates a widget that controls where a child of a [Stack] is positioned.

Only two out of the three horizontal values (`start`, `end`, [width]), and only two out of the three vertical values ([top], [bottom], [height]), can be set. In each case, at least one of the three must be null.

If `textDirection` is [TextDirection.rtl], then the `start` argument is used for the [right] property and the `end` argument is used for the [left] property. Otherwise, if `textDirection` is [TextDirection.ltr], then the `start` argument is used for the [left] property and the `end` argument is used for the [right] property.

See also:

- [PositionedDirectional], which adapts to the ambient [Directionality].

### fill

```dart
const Positioned.fill({
  Key? key,
  double? left = 0.0,
  double? top = 0.0,
  double? right = 0.0,
  double? bottom = 0.0,
  required Widget child,
})
```

Creates a Positioned object with [left], [top], [right], and [bottom] set to 0.0 unless a value for them is passed.

### fromRect

```dart
Positioned.fromRect({Key? key, required Rect rect, required Widget child})
```

Creates a Positioned object with the values from the given [Rect].

This sets the [left], [top], [width], and [height] properties from the given [Rect]. The [right] and [bottom] properties are set to null.

### fromRelativeRect

```dart
Positioned.fromRelativeRect({
  Key? key,
  required RelativeRect rect,
  required Widget child,
})
```

Creates a Positioned object with the values from the given [RelativeRect].

This sets the [left], [top], [right], and [bottom] properties from the given [RelativeRect]. The [height] and [width] properties are set to null.

## 实例属性

### bottom
The distance that the child's bottom edge is inset from the bottom of the stack.

Only two out of the three vertical values ([top], [bottom], [height]) can be set. The third must be null.

If all three are null, the [Stack.alignment] is used to position the child vertically.

### height
The child's height.

Only two out of the three vertical values ([top], [bottom], [height]) can be set. The third must be null.

If all three are null, the [Stack.alignment] is used to position the child vertically.

### left
The distance that the child's left edge is inset from the left of the stack.

Only two out of the three horizontal values ([left], [right], [width]) can be set. The third must be null.

If all three are null, the [Stack.alignment] is used to position the child horizontally.

### right
The distance that the child's right edge is inset from the right of the stack.

Only two out of the three horizontal values ([left], [right], [width]) can be set. The third must be null.

If all three are null, the [Stack.alignment] is used to position the child horizontally.

### top
The distance that the child's top edge is inset from the top of the stack.

Only two out of the three vertical values ([top], [bottom], [height]) can be set. The third must be null.

If all three are null, the [Stack.alignment] is used to position the child vertically.

### width
The child's width.

Only two out of the three horizontal values ([left], [right], [width]) can be set. The third must be null.

If all three are null, the [Stack.alignment] is used to position the child horizontally.

