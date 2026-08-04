---
title: RawMenuOverlayInfo
slug: RawMenuOverlayInfo-class
---

Anchor and menu information passed to [RawMenuAnchor].

## 构造函数

### new

```dart
const RawMenuOverlayInfo({
  required ui.Rect anchorRect,
  required ui.Size overlaySize,
  required Object tapRegionGroupId,
  Offset? position,
})
```

Creates a [RawMenuOverlayInfo].

## 实例属性

### anchorRect
The position of the anchor widget that the menu is attached to, relative to the nearest ancestor [Overlay] when [RawMenuAnchor.useRootOverlay] is false, or the root [Overlay] when [RawMenuAnchor.useRootOverlay] is true.

### overlaySize
The [Size] of the overlay that the menu is being shown in.

### position
The `position` argument passed to [MenuController.open].

The position should be used to offset the menu relative to the top-left corner of the anchor.

### tapRegionGroupId
The [TapRegion.groupId] of the [TapRegion] that wraps widgets in this menu system.

