---
title: SelectableRegionSelectionStatus
slug: SelectableRegionSelectionStatus-enum
---

The status of the selection under a [SelectableRegion].

This value can be accessed for a [SelectableRegion] by using [SelectableRegionSelectionStatusScope.maybeOf].

This value under a [SelectableRegion] is updated frequently during selection gestures such as clicks and taps to select and keyboard shortcuts.

## 枚举值

### changing
Indicates that the selection under a [SelectableRegion] is changing.

A [SelectableRegion]s selection is changing when it is being updated by user through selection gestures and keyboard shortcuts. For example, during a text selection drag with a click + drag, a [SelectableRegion]s selection is considered changing until the user releases the click, then it will be considered finalized.

### finalized
Indicates that the selection under a [SelectableRegion] is finalized.

A [SelectableRegion]s selection is finalized when it is no longer being updated by the user through selection gestures or keyboard shortcuts. For example, the selection will be finalized on a mouse drag end, touch long press drag end, a single click to collapse the selection, a double click/tap to select a word, ctrl + A / cmd + A to select all, or a triple click/tap to select a paragraph.

