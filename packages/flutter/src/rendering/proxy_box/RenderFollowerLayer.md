---
title: RenderFollowerLayer
slug: RenderFollowerLayer-class
---

Transform the child so that its origin is [offset] from the origin of the [RenderLeaderLayer] with the same [LayerLink].

The [RenderLeaderLayer] in question must be earlier in the paint order.

Hit testing on descendants of this render object will only work if the target position is within the box that this render object's parent considers to be hittable.

See also:

- [CompositedTransformFollower], the corresponding widget.
- [FollowerLayer], the layer that this render object creates.

## 构造函数

### new

```dart
RenderFollowerLayer({
  required LayerLink link,
  bool showWhenUnlinked = true,
  Offset offset = Offset.zero,
  Alignment leaderAnchor = Alignment.topLeft,
  Alignment followerAnchor = Alignment.topLeft,
  RenderBox? child,
})
```

Creates a render object that uses a [FollowerLayer].

## 实例属性

### followerAnchor
no setter
The anchor point on this [RenderFollowerLayer] that will line up with [followerAnchor] on the linked [RenderLeaderLayer].

{@macro flutter.rendering.RenderFollowerLayer.leaderAnchor}

Defaults to [Alignment.topLeft].

### layer
override
no setter
The layer we created when we were last painted.

### leaderAnchor
no setter
The anchor point on the linked [RenderLeaderLayer] that [followerAnchor] will line up with.

{@template flutter.rendering.RenderFollowerLayer.leaderAnchor}
For example, when [leaderAnchor] and [followerAnchor] are both [Alignment.topLeft], this [RenderFollowerLayer] will be top left aligned with the linked [RenderLeaderLayer]. When [leaderAnchor] is [Alignment.bottomLeft] and [followerAnchor] is [Alignment.topLeft], this [RenderFollowerLayer] will be left aligned with the linked [RenderLeaderLayer], and its top edge will line up with the [RenderLeaderLayer]'s bottom edge.
{@endtemplate}

Defaults to [Alignment.topLeft].

### link
no setter
The link object that connects this [RenderFollowerLayer] with a [RenderLeaderLayer] earlier in the paint order.

### offset
no setter
The offset to apply to the origin of the linked [RenderLeaderLayer] to obtain this render object's origin.

### showWhenUnlinked
no setter
Whether to show the render object's contents when there is no corresponding [RenderLeaderLayer] with the same [link].

When the render object is linked, the child is positioned such that it has the same global position as the linked [RenderLeaderLayer].

When the render object is not linked, then: if [showWhenUnlinked] is true, the child is visible and not repositioned; if it is false, then child is hidden, and its hit testing is also disabled.

## 实例方法

### getCurrentTransform

```dart
Matrix4 getCurrentTransform()
```

Return the transform that was used in the last composition phase, if any.

If the [FollowerLayer] has not yet been created, was never composited, or was unable to determine the transform (see [FollowerLayer.getLastTransform]), this returns the identity matrix (see [Matrix4.identity].

