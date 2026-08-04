---
title: TapRegion
slug: TapRegion-class
---

A widget that defines a region that can detect taps inside or outside of itself and any group of regions it belongs to, without participating in the [gesture disambiguation](https://flutter.dev/to/gesture-disambiguation) system (other than to consume tap down events if [consumeOutsideTaps] is true).

This widget indicates to the nearest ancestor [TapRegionSurface] that the region occupied by its child will participate in the tap detection for that surface.

If this region belongs to a group (by virtue of its [groupId]), all the regions in the group will act as one.

If there is no [TapRegionSurface] ancestor, [TapRegion] will do nothing.

[TapRegion] is aware of the [Route]s in the [Navigator], so that [onTapOutside] or [onTapUpOutside] isn't called after the user navigates to a different page.

{@tool dartpad}
This example shows a [TapRegion] that updates a status message when taps are detected inside or outside of the outlined area.

** See code in examples/api/lib/widgets/tap_region/tap_region.0.dart **
{@end-tool}

{@tool dartpad}
This example shows two [TapRegion]s sharing a [groupId]. Tapping inside either box triggers [onTapInside] for both, and tapping outside triggers [onTapOutside] for both, because grouped regions are treated as one.

** See code in examples/api/lib/widgets/tap_region/tap_region.1.dart **
{@end-tool}

## 构造函数

### new

```dart
const TapRegion({
  Key? key,
  required Widget? child,
  bool enabled = true,
  HitTestBehavior behavior = HitTestBehavior.deferToChild,
  TapRegionCallback? onTapOutside,
  TapRegionCallback? onTapInside,
  TapRegionUpCallback? onTapUpOutside,
  TapRegionUpCallback? onTapUpInside,
  Object? groupId,
  bool consumeOutsideTaps = false,
  String? debugLabel,
})
```

Creates a const [TapRegion].

The [child] argument is required.

## 实例属性

### behavior
How to behave during hit testing when deciding how the hit test propagates to children and whether to consider targets behind this [TapRegion].

Defaults to [HitTestBehavior.deferToChild].

See [HitTestBehavior] for the allowed values and their meanings.

### consumeOutsideTaps
If true, then the group that this region belongs to will stop the propagation of all events in the gesture arena.

This is useful if you want to block events from being given to a [GestureDetector] when [onTapOutside] is called.

If other [TapRegion]s with the same [groupId] have [consumeOutsideTaps] set to false, but this one is true, then this one will take precedence, and the event will be consumed.

Defaults to false.

### debugLabel
An optional debug label to help with debugging in debug mode.

Will be null in release mode.

### enabled
Whether or not this [TapRegion] is enabled as part of the composite region.

### groupId
An optional group ID that groups [TapRegion]s together so that they operate as one region. If any member of a group is hit by a particular tap, then the [onTapOutside] / [onTapUpOutside] will not be called for any members of the group. If any member of the group is hit, then all members will have their [onTapInside] / [onTapUpInside] called.

If the group id is null, then only this region is hit tested.

### onTapInside
A callback to be invoked when a tap down is detected inside of this [TapRegion], or any other tap region with the same [groupId], if any.

The [PointerDownEvent] passed to the function is the event that caused the notification. If this region is part of a group (i.e. [groupId] is set), then it's possible that the event may be outside of this immediate region, although it will be within the region of one of the group members.

See also:
- [onTapUpInside], which is called when a tap up is detected inside of this region.

### onTapOutside
A callback to be invoked when a tap down is detected outside of this [TapRegion] and any other region with the same [groupId], if any.

The [PointerDownEvent] passed to the function is the event that caused the notification. If this region is part of a group (i.e. [groupId] is set), then it's possible that the event may be outside of this immediate region, although it will be within the region of one of the group members.

See also:
- [onTapUpOutside], which is called when a tap up is detected outside of this region.

### onTapUpInside
A callback to be invoked when a tap up is detected inside of this [TapRegion], or any other tap region with the same [groupId], if any.

The [PointerUpEvent] passed to the function is the event that caused the notification. If this region is part of a group (i.e. [groupId] is set), then it's possible that the event may be outside of this immediate region, although it will be within the region of one of the group members.

See also:
- [onTapInside], which is called when a tap down is detected inside of this region.

### onTapUpOutside
A callback to be invoked when a tap up is detected outside of this [TapRegion] and any other region with the same [groupId], if any.

The [PointerUpEvent] passed to the function is the event that caused the notification. If this region is part of a group (i.e. [groupId] is set), then it's possible that the event may be outside of this immediate region, although it will be within the region of one of the group members.

See also:
- [onTapOutside], which is called when a tap down is detected outside of this region.

