---
title: SelectionEdgeUpdateEvent
slug: SelectionEdgeUpdateEvent-class
---

更新一个选区边缘。

一个活动的选区包含两个边缘：起始和结束。使用 [type] 判断此事件适用于哪个边缘。如果 [type] 为 [SelectionEventType.startEdgeUpdate]，则该事件更新起始边缘；如果 [type] 为 [SelectionEventType.endEdgeUpdate]，则该事件更新结束边缘。

[globalPosition] 包含该边缘的新偏移量。

[granularity] 包含选区边缘应移动的粒度。目前仅支持 [TextGranularity.character] 和 [TextGranularity.word]。

当框架在 [SelectionArea] 的手势识别器中检测到鼠标设备的 [TapDragStartDetails]，或选择控点被拖动到新位置时，会分发此事件。

## 构造函数

### forEnd

```dart
const SelectionEdgeUpdateEvent.forEnd({
  required Offset globalPosition,
  TextGranularity? granularity,
})
```

创建一个选区结束边缘更新事件。

[globalPosition] 包含选区结束边缘的新位置。

[granularity] 包含选区边缘应移动的粒度，默认值为 [TextGranularity.character]。

### forStart

```dart
const SelectionEdgeUpdateEvent.forStart({
  required Offset globalPosition,
  TextGranularity? granularity,
})
```

创建一个选区起始边缘更新事件。

[globalPosition] 包含选区起始边缘的位置。

[granularity] 包含选区边缘应移动的粒度，默认值为 [TextGranularity.character]。

## 实例属性

### globalPosition

选区边缘的新位置。

### granularity

选区移动所使用的粒度。

目前仅支持 [TextGranularity.character] 和 [TextGranularity.word]。

默认值为 [TextGranularity.character]。
