---
title: RenderTapRegionSurface
slug: RenderTapRegionSurface-class
---

A render object that provides notification of a tap inside or outside of a set of registered regions, without participating in the [gesture disambiguation](https://flutter.dev/to/gesture-disambiguation) system (other than to consume tap down events if [TapRegion.consumeOutsideTaps] is true).

The regions are defined by adding [RenderTapRegion] render objects in the render tree around the regions of interest, and they will register with this [RenderTapRegionSurface]. Each of the tap regions can optionally belong to a group by assigning a [RenderTapRegion.groupId], where all the regions with the same groupId act as if they were all one region.

When a tap down or tap up outside of a registered region or region group is detected, its [TapRegion.onTapOutside] or [TapRegion.onTapUpOutside] callback is called, respectively. If the tap is outside one member of a group, but inside another, no notification is made.

When a tap down or tap up inside of a registered region or region group is detected, its [TapRegion.onTapInside] or [TapRegion.onTapUpInside] callback is called, respectively. If the tap is inside one member of a group, all members are notified.

The [RenderTapRegionSurface] should be defined at the highest level needed to encompass the entire area where taps should be monitored. This is typically around the entire app. If the entire app isn't covered, then taps outside of the [RenderTapRegionSurface] will be ignored and no [RenderTapRegion.onTapOutside] or [RenderTapRegion.onTapUpOutside] calls will be made for those events. The [WidgetsApp], [MaterialApp] and [CupertinoApp] automatically include a [RenderTapRegionSurface] around the entire app.

[RenderTapRegionSurface] does not participate in the [gesture disambiguation](https://flutter.dev/to/gesture-disambiguation) system, so if multiple [RenderTapRegionSurface]s are active at the same time, they will all fire, and so will any other gestures recognized by a [GestureDetector] or other pointer event handlers.

[RenderTapRegion]s register only with the nearest ancestor [RenderTapRegionSurface].

See also:

- [TapRegionSurface], a widget that inserts a [RenderTapRegionSurface] into the render tree.
- [TapRegionRegistry.of], which can find the nearest ancestor [RenderTapRegionSurface], which is a [TapRegionRegistry].

