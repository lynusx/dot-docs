---
title: RawMenuOverlayInfo
slug: RawMenuOverlayInfo-class
---

传给 [RawMenuAnchor] 的锚点和菜单信息。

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

创建一个 [RawMenuOverlayInfo]。

## 实例属性

### anchorRect

菜单所附加的锚点组件的位置：当 [RawMenuAnchor.useRootOverlay] 为 false 时，相对于最近的祖先 [Overlay]；当为 true 时，相对于根 [Overlay]。

### overlaySize

显示该菜单所在浮层的 [Size]。

### position

传给 [MenuController.open] 的 `position` 参数。

该位置应用于相对锚点左上角对菜单做偏移。

### tapRegionGroupId

包裹该菜单系统内组件的 [TapRegion] 的 [TapRegion.groupId]。
