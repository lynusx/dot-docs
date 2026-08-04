---
title: RevealedOffset
slug: RevealedOffset-class
---

Return value for [RenderAbstractViewport.getOffsetToReveal].

It indicates the [offset] required to reveal an element in a viewport and the [rect] position said element would have in the viewport at that [offset].

## 构造函数

### new

```dart
const RevealedOffset({required double offset, required Rect rect})
```

Instantiates a return value for [RenderAbstractViewport.getOffsetToReveal].

## 静态方法

### clampOffset

```dart
RevealedOffset? clampOffset({
  required RevealedOffset leadingEdgeOffset,
  required RevealedOffset trailingEdgeOffset,
  required double currentOffset,
})
```

Determines which provided leading or trailing edge of the viewport, as [RevealedOffset]s, will be used for [RenderViewportBase.showInViewport] accounting for the size and already visible portion of the [RenderObject] that is being revealed.

Also used by [RenderTwoDimensionalViewport.showInViewport] for each horizontal and vertical [Axis].

If the target [RenderObject] is already fully visible, this will return null.

## 实例属性

### offset
Offset for the viewport to reveal a specific element in the viewport.

See also:

- [RenderAbstractViewport.getOffsetToReveal], which calculates this value for a specific element.

### rect
The [Rect] in the outer coordinate system of the viewport at which the to-be-revealed element would be located if the viewport's offset is set to [offset].

A viewport usually has two coordinate systems and works as an adapter between the two:

The inner coordinate system has its origin at the top left corner of the content that moves inside the viewport. The origin of this coordinate system usually moves around relative to the leading edge of the viewport when the viewport offset changes.

The outer coordinate system has its origin at the top left corner of the visible part of the viewport. This origin stays at the same position regardless of the current viewport offset.

In other words: [rect] describes where the revealed element would be located relative to the top left corner of the visible part of the viewport if the viewport's offset is set to [offset].

See also:

- [RenderAbstractViewport.getOffsetToReveal], which calculates this value for a specific element.

