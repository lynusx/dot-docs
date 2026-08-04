---
title: ScrollPositionAlignmentPolicy
slug: ScrollPositionAlignmentPolicy-enum
---

The policy to use when applying the `alignment` parameter of [ScrollPosition.ensureVisible].

## 枚举值

### explicit
Use the `alignment` property of [ScrollPosition.ensureVisible] to decide where to align the visible object.

### keepVisibleAtEnd
Find the bottom edge of the scroll container, and scroll the container, if necessary, to show the bottom of the object.

For example, find the bottom edge of the scroll container. If the bottom edge of the item is below the bottom edge of the scroll container, scroll the item so that the bottom of the item is just visible. If the entire item is already visible, then do nothing.

### keepVisibleAtStart
Find the top edge of the scroll container, and scroll the container if necessary to show the top of the object.

For example, find the top edge of the scroll container. If the top edge of the item is above the top edge of the scroll container, scroll the item so that the top of the item is just visible. If the entire item is already visible, then do nothing.

