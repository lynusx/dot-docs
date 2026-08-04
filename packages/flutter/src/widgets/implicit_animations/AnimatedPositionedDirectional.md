---
title: AnimatedPositionedDirectional
slug: AnimatedPositionedDirectional-class
---

Animated version of [PositionedDirectional] which automatically transitions the child's position over a given duration whenever the given position changes.

The ambient [Directionality] is used to determine whether [start] is to the left or to the right.

Only works if it's the child of a [Stack].

This widget is a good choice if the _size_ of the child would end up changing as a result of this animation. If the size is intended to remain the same, with only the _position_ changing over time, then consider [SlideTransition] instead. [SlideTransition] only triggers a repaint each frame of the animation, whereas [AnimatedPositionedDirectional] will trigger a relayout as well. ([SlideTransition] is also text-direction-aware.)

Here's an illustration of what using this widget looks like, using a [curve] of [Curves.fastOutSlowIn].
{@animation 250 266 https://flutter.github.io/assets-for-api-docs/assets/widgets/animated_positioned_directional.mp4}

See also:

- [AnimatedPositioned], which specifies the widget's position visually (the same as this widget, but for animating [Positioned]).

## 构造函数

### new

```dart
const AnimatedPositionedDirectional({
  Key? key,
  required Widget child,
  double? start,
  double? top,
  double? end,
  double? bottom,
  double? width,
  double? height,
  Curve curve,
  required Duration duration,
  VoidCallback? onEnd,
})
```

Creates a widget that animates its position implicitly.

Only two out of the three horizontal values ([start], [end], [width]), and only two out of the three vertical values ([top], [bottom], [height]), can be set. In each case, at least one of the three must be null.

## 实例属性

### bottom
The offset of the child's bottom edge from the bottom of the stack.

### child
The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}

### end
The offset of the child's end edge from the end of the stack.

### height
The child's height.

Only two out of the three vertical values ([top], [bottom], [height]) can be set. The third must be null.

### start
The offset of the child's start edge from the start of the stack.

### top
The offset of the child's top edge from the top of the stack.

### width
The child's width.

Only two out of the three horizontal values ([start], [end], [width]) can be set. The third must be null.

