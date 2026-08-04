---
title: OverlayChildLocation
slug: OverlayChildLocation-enum
---

The location of the [Overlay] that an [OverlayPortal] renders its overlay child on.

This is typically used in [OverlayPortal].

## 枚举值

### nearestOverlay
The [OverlayPortal] renders its overlay child on the closest ancestor [Overlay] above the widget tree.

### rootOverlay
The [OverlayPortal] renders its overlay child on the root [Overlay] above the widget tree.

In case of multi-view apps, the root [Overlay] refers to the first Overlay below the View.

