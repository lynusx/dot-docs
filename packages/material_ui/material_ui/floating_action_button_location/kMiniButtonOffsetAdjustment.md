---
title: kMiniButtonOffsetAdjustment
slug: kMiniButtonOffsetAdjustment-variable
---

If a [FloatingActionButton] is used on a [Scaffold] in certain positions, it is moved [kMiniButtonOffsetAdjustment] pixels closer to the edge of the screen.

This is intended to be used with [FloatingActionButton.mini] set to true, so that the floating action button appears to align with [CircleAvatar]s in the [ListTile.leading] slot of a [ListTile] in a [ListView] in the [Scaffold.body].

More specifically:

- In the following positions, the [FloatingActionButton] is moved _horizontally_ closer to the edge of the screen:
- [FloatingActionButtonLocation.miniStartTop]
- [FloatingActionButtonLocation.miniStartFloat]
- [FloatingActionButtonLocation.miniStartDocked]
- [FloatingActionButtonLocation.miniEndTop]
- [FloatingActionButtonLocation.miniEndFloat]
- [FloatingActionButtonLocation.miniEndDocked]
- In the following positions, the [FloatingActionButton] is moved _vertically_ closer to the bottom of the screen:
- [FloatingActionButtonLocation.miniStartFloat]
- [FloatingActionButtonLocation.miniCenterFloat]
- [FloatingActionButtonLocation.miniEndFloat]
