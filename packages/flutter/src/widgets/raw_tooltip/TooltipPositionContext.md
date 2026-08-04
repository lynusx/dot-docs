---
title: TooltipPositionContext
slug: TooltipPositionContext-class
---

Contextual information for positioning a tooltip.

This immutable data class contains all the necessary information for computing the position of a tooltip relative to its target widget.

See also:

- [TooltipPositionDelegate], which uses this context to compute tooltip positions.

## 构造函数

### new

```dart
const TooltipPositionContext({
  required Offset target,
  required Size targetSize,
  required Size tooltipSize,
  required double verticalOffset,
  bool preferBelow = true,
  Size overlaySize = Size.infinite,
})
```

Creates a tooltip position context.

## 实例属性

### overlaySize
The size of the overlay within which the tooltip is displayed.

### preferBelow
Whether the tooltip prefers to be positioned below the target.

### target
The center point of the target widget in the global coordinate system.

### targetSize
The size of the target widget that triggers the tooltip.

### tooltipSize
The size of the tooltip itself.

### verticalOffset
The configured vertical offset.

