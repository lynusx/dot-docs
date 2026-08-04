---
title: CompositedTransformFollower
slug: CompositedTransformFollower-class
---

A widget that follows a [CompositedTransformTarget].

When this widget is composited during the compositing phase (which comes after the paint phase, as described in [WidgetsBinding.drawFrame]), it applies a transformation that brings [targetAnchor] of the linked [CompositedTransformTarget] and [followerAnchor] of this widget together. The two anchor points will have the same global coordinates, unless [offset] is not [Offset.zero], in which case [followerAnchor] will be offset by [offset] in the linked [CompositedTransformTarget]'s coordinate space.

The [LayerLink] object used as the [link] must be the same object as that provided to the matching [CompositedTransformTarget].

The [CompositedTransformTarget] must come earlier in the paint order than this [CompositedTransformFollower].

Hit testing on descendants of this widget will only work if the target position is within the box that this widget's parent considers to be hittable. If the parent covers the screen, this is trivially achievable, so this widget is usually used as the root of an [OverlayEntry] in an app-wide [Overlay] (e.g. as created by the [MaterialApp] widget's [Navigator]).

{@template flutter.widgets.CompositedTransformFollower.overlayPortal}
[CompositedTransformFollower] and [CompositedTransformTarget] are incompatible with [OverlayPortal.overlayChildLayoutBuilder] and thus must not be used together. Consider using [OverlayPortal.overlayChildLayoutBuilder] instead
{@endtemplate}

See also:

- [CompositedTransformTarget], the widget that this widget can target.
- [FollowerLayer], the layer that implements this widget's logic.
- [Transform], which applies an arbitrary transform to a child.
- [OverlayPortal.overlayChildLayoutBuilder], which achieves a similar target-following effect, but also allows the follower to be sized and positioned dynamically based on the target's size and position.

## 构造函数

### new

```dart
const CompositedTransformFollower({
  Key? key,
  required LayerLink link,
  bool showWhenUnlinked = true,
  Offset offset = Offset.zero,
  Alignment targetAnchor = Alignment.topLeft,
  Alignment followerAnchor = Alignment.topLeft,
  Widget? child,
})
```

Creates a composited transform target widget.

If the [link] property was also provided to a [CompositedTransformTarget], that widget must come earlier in the paint order.

The [showWhenUnlinked] and [offset] properties must also not be null.

## 实例属性

### followerAnchor
The anchor point on this widget that will line up with [targetAnchor] on the linked [CompositedTransformTarget].

{@macro flutter.widgets.CompositedTransformFollower.targetAnchor}

Defaults to [Alignment.topLeft].

### link
The link object that connects this [CompositedTransformFollower] with a [CompositedTransformTarget].

### offset
The additional offset to apply to the [targetAnchor] of the linked [CompositedTransformTarget] to obtain this widget's [followerAnchor] position.

### showWhenUnlinked
Whether to show the widget's contents when there is no corresponding [CompositedTransformTarget] with the same [link].

When the widget is linked, the child is positioned such that it has the same global position as the linked [CompositedTransformTarget].

When the widget is not linked, then: if [showWhenUnlinked] is true, the child is visible and not repositioned; if it is false, then child is hidden.

### targetAnchor
The anchor point on the linked [CompositedTransformTarget] that [followerAnchor] will line up with.

{@template flutter.widgets.CompositedTransformFollower.targetAnchor}
For example, when [targetAnchor] and [followerAnchor] are both [Alignment.topLeft], this widget will be top left aligned with the linked [CompositedTransformTarget]. When [targetAnchor] is [Alignment.bottomLeft] and [followerAnchor] is [Alignment.topLeft], this widget will be left aligned with the linked [CompositedTransformTarget], and its top edge will line up with the [CompositedTransformTarget]'s bottom edge.
{@endtemplate}

Defaults to [Alignment.topLeft].

