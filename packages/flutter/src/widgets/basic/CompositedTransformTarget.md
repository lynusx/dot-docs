---
title: CompositedTransformTarget
slug: CompositedTransformTarget-class
---

A widget that can be targeted by a [CompositedTransformFollower].

When this widget is composited during the compositing phase (which comes after the paint phase, as described in [WidgetsBinding.drawFrame]), it updates the [link] object so that any [CompositedTransformFollower] widgets that are subsequently composited in the same frame and were given the same [LayerLink] can position themselves at the same screen location.

A single [CompositedTransformTarget] can be followed by multiple [CompositedTransformFollower] widgets.

The [CompositedTransformTarget] must come earlier in the paint order than any linked [CompositedTransformFollower]s.

{@macro flutter.widgets.CompositedTransformFollower.overlayPortal}

See also:

- [CompositedTransformFollower], the widget that can target this one.
- [LeaderLayer], the layer that implements this widget's logic.
- [OverlayPortal.overlayChildLayoutBuilder], which achieves a similar target-following effect, but also allows the follower to be sized and positioned dynamically based on the target's size and position.

## 构造函数

### new

```dart
const CompositedTransformTarget({
  Key? key,
  required LayerLink link,
  Widget? child,
})
```

Creates a composited transform target widget.

The [link] property must not be currently used by any other [CompositedTransformTarget] object that is in the tree.

## 实例属性

### link
The link object that connects this [CompositedTransformTarget] with one or more [CompositedTransformFollower]s.

The link must not be associated with another [CompositedTransformTarget] that is also being painted.

