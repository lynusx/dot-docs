---
title: RenderTapRegion
slug: RenderTapRegion-class
---

A render object that defines a region that can detect taps inside or outside of itself and any group of regions it belongs to, without participating in the [gesture disambiguation](https://flutter.dev/to/gesture-disambiguation) system.

This render object indicates to the nearest ancestor [TapRegionSurface] that the region occupied by its child (or itself if [behavior] is [HitTestBehavior.opaque]) will participate in the tap detection for that surface.

If this region belongs to a group (by virtue of its [groupId]), all the regions in the group will act as one.

If there is no [RenderTapRegionSurface] ancestor in the render tree, [RenderTapRegion] will do nothing.

The [behavior] attribute describes how to behave during hit testing when deciding how the hit test propagates to children and whether to consider targets behind the tap region. Defaults to [HitTestBehavior.deferToChild]. See [HitTestBehavior] for the allowed values and their meanings.

See also:

- [TapRegion], a widget that inserts a [RenderTapRegion] into the render tree.

## 构造函数

### new

```dart
RenderTapRegion({
  TapRegionRegistry? registry,
  bool enabled = true,
  bool consumeOutsideTaps = false,
  TapRegionCallback? onTapOutside,
  TapRegionCallback? onTapInside,
  TapRegionUpCallback? onTapUpOutside,
  TapRegionUpCallback? onTapUpInside,
  HitTestBehavior behavior = HitTestBehavior.deferToChild,
  Object? groupId,
  String? debugLabel,
})
```

Creates a [RenderTapRegion].

## 实例属性

### consumeOutsideTaps
no setter
Whether or not the tap event that triggers a call to [onTapOutside] or [onTapUpOutside] will continue on to participate in the gesture arena.

If any [RenderTapRegion] in the same group has [consumeOutsideTaps] set to true, then the tap down event will be consumed before other gesture recognizers can process them.

### debugLabel
A label used in debug builds. Will be null in release builds.

### enabled
no setter
Whether or not this region should participate in the composite region.

### groupId
no setter
An optional group ID that groups [RenderTapRegion]s together so that they operate as one region. If any member of a group is hit by a particular tap, then the [onTapOutside] / [onTapUpOutside] will not be called for any members of the group. If any member of the group is hit, then all members will have their [onTapInside] / [onTapUpInside] called.

If the group id is null, then only this region is hit tested.

### onTapInside
A callback to be invoked when a tap down is detected inside of this [RenderTapRegion], or any other tap region with the same [groupId], if any.

The [PointerDownEvent] passed to the function is the event that caused the notification. If this region is part of a group (i.e. [groupId] is set), then it's possible that the event may be outside of this immediate region, although it will be within the region of one of the group members.

### onTapOutside
A callback to be invoked when a tap down is detected outside of this [RenderTapRegion] and any other region with the same [groupId], if any.

The [PointerDownEvent] passed to the function is the event that caused the notification. If this region is part of a group (i.e. [groupId] is set), then it's possible that the event may be outside of this immediate region, although it will be within the region of one of the group members.

### onTapUpInside
A callback to be invoked when a tap up is detected inside of this [RenderTapRegion], or any other tap region with the same [groupId], if any.

The [PointerUpEvent] passed to the function is the event that caused the notification. If this region is part of a group (i.e. [groupId] is set), then it's possible that the event may be outside of this immediate region, although it will be within the region of one of the group members.

### onTapUpOutside
A callback to be invoked when a tap up is detected outside of this [RenderTapRegion] and any other region with the same [groupId], if any.

The [PointerUpEvent] passed to the function is the event that caused the notification. If this region is part of a group (i.e. [groupId] is set), then it's possible that the event may be outside of this immediate region, although it will be within the region of one of the group members.

### registry
no setter
The registry that this [RenderTapRegion] should register with.

If the [registry] is null, then this region will not be registered anywhere, and will not do any tap detection.

A [RenderTapRegionSurface] is a [TapRegionRegistry].

