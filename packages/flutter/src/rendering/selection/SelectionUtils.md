---
title: SelectionUtils
slug: SelectionUtils-class
---

一个实用工具类，提供了用于处理选择事件的实用方法。

## 静态方法

### adjustDragOffset

```dart
Offset adjustDragOffset(
  Rect targetRect,
  Offset point, {
  TextDirection direction = TextDirection.ltr,
})
```

根据目标矩形调整拖动偏移量。

如果偏移量位于目标矩形之外，此方法会将其移动到矩形内部。

用于处理拖动发生在某个 [Selectable] 矩形之外的情况。

具体逻辑如下：![](https://flutter.github.io/assets-for-api-docs/assets/rendering/adjust_drag_offset.png)

对于矩形内部的点：其有效位置保持不变。

对于区域 1 内的点：若文字方向为 ltr，则移动到矩形的左上角；若为 rtl，则移动到右上角。

对于区域 2 内的点：若文字方向为 ltr，则移动到矩形的右下角；若为 rtl，则移动到左下角。

### getResultBasedOnRect

```dart
SelectionResult getResultBasedOnRect(Rect targetRect, Offset point)
```

仅根据目标矩形确定 [SelectionResult]。

如果 `point` 位于 `targetRect` 内部，此方法返回 [SelectionResult.end]；如果 `point` 在屏幕顺序中被认为低于 `targetRect`，则返回 [SelectionResult.previous]；如果该点在屏幕顺序中被认为高于 `targetRect`，则返回 [SelectionResult.next]。
