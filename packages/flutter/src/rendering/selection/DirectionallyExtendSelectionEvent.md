---
title: DirectionallyExtendSelectionEvent
slug: DirectionallyExtendSelectionEvent-class
---

按照给定的 [direction] 扩展当前选区。

要处理此事件，需根据 [isEnd] 指定的选区边缘，按 [direction] 移动对应的选区边缘。

移动始终基于 [dx]。该值使用全局坐标，表示跨行移动时选区边缘应移动到的水平偏移量。

## 构造函数

### new

```dart
const DirectionallyExtendSelectionEvent({
  required double dx,
  required bool isEnd,
  required SelectionExtendDirection direction,
})
```

创建一个 [DirectionallyExtendSelectionEvent]。

## 实例属性

### direction

此事件的方向性移动。

另请参阅：

- [SelectionExtendDirection]，其中说明了如何处理各个枚举值。

### dx

选区应移动到的水平偏移量。

该偏移量使用全局坐标。

### isEnd

此事件是否正在更新选区的结束边缘。

## 实例方法

### copyWith

```dart
DirectionallyExtendSelectionEvent copyWith({
  double? dx,
  bool? isEnd,
  SelectionExtendDirection? direction,
})
```

复制此对象，并用新值替换其属性。
