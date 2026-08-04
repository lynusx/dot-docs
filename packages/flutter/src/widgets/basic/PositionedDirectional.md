---
title: PositionedDirectional
slug: PositionedDirectional-class
---

A widget that controls where a child of a [Stack] is positioned without committing to a specific [TextDirection].

The ambient [Directionality] is used to determine whether [start] is to the left or to the right.

A [PositionedDirectional] widget must be a descendant of a [Stack], and the path from the [PositionedDirectional] widget to its enclosing [Stack] must contain only [StatelessWidget]s or [StatefulWidget]s (not other kinds of widgets, like [RenderObjectWidget]s).

If a widget is wrapped in a [PositionedDirectional], then it is a _positioned_ widget in its [Stack]. If the [top] property is non-null, the top edge of this child/ will be positioned [top] layout units from the top of the stack widget. The [start], [bottom], and [end] properties work analogously.

If both the [top] and [bottom] properties are non-null, then the child will be forced to have exactly the height required to satisfy both constraints. Similarly, setting the [start] and [end] properties to non-null values will force the child to have a particular width. Alternatively the [width] and [height] properties can be used to give the dimensions, with one corresponding position property (e.g. [top] and [height]).

See also:

- [Positioned], which specifies the widget's position visually.
- [Positioned.directional], which also specifies the widget's horizontal position using [start] and [end] but has an explicit [TextDirection].
- [AnimatedPositionedDirectional], which automatically transitions the child's position over a given duration whenever the given position changes.

## 构造函数

### new

```dart
const PositionedDirectional({
  Key? key,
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

See also:

- [Positioned.directional], which also specifies the widget's horizontal position using [start] and [end] but has an explicit [TextDirection].

## 实例属性

### bottom
The distance that the child's bottom edge is inset from the bottom of the stack.

Only two out of the three vertical values ([top], [bottom], [height]) can be set. The third must be null.

### child
The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}

### end
The distance that the child's trailing edge is inset from the trailing edge of the stack.

Only two out of the three horizontal values ([start], [end], [width]) can be set. The third must be null.

### height
The child's height.

Only two out of the three vertical values ([top], [bottom], [height]) can be set. The third must be null.

### start
The distance that the child's leading edge is inset from the leading edge of the stack.

Only two out of the three horizontal values ([start], [end], [width]) can be set. The third must be null.

### top
The distance that the child's top edge is inset from the top of the stack.

Only two out of the three vertical values ([top], [bottom], [height]) can be set. The third must be null.

### width
The child's width.

Only two out of the three horizontal values ([start], [end], [width]) can be set. The third must be null.

