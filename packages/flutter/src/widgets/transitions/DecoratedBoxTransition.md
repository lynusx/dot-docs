---
title: DecoratedBoxTransition
slug: DecoratedBoxTransition-class
---

Animated version of a [DecoratedBox] that animates the different properties of its [Decoration].

Here's an illustration of the [DecoratedBoxTransition] widget, with it's [decoration] animated by a [CurvedAnimation] set to [Curves.decelerate]:
{@animation 300 378 https://flutter.github.io/assets-for-api-docs/assets/widgets/decorated_box_transition.mp4}

{@tool dartpad}
The following code implements the [DecoratedBoxTransition] as seen in the video above:

** See code in examples/api/lib/widgets/transitions/decorated_box_transition.0.dart **
{@end-tool}

See also:

- [DecoratedBox], which also draws a [Decoration] but is not animated.
- [AnimatedContainer], a more full-featured container that also animates on decoration using an internal animation.

## 构造函数

### new

```dart
const DecoratedBoxTransition({
  Key? key,
  required Animation<Decoration> decoration,
  DecorationPosition position = DecorationPosition.background,
  required Widget child,
})
```

Creates an animated [DecoratedBox] whose [Decoration] animation updates the widget.

See also:

- [DecoratedBox.new]

## 实例属性

### child
The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}

### decoration
Animation of the decoration to paint.

Can be created using a [DecorationTween] interpolating typically between two [BoxDecoration].

### position
Whether to paint the box decoration behind or in front of the child.

