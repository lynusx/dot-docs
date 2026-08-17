---
title: GranularlyExtendSelectionEvent
slug: GranularlyExtendSelectionEvent-class
---

按照给定的 [TextGranularity] 扩展选区的起始或结束位置。

要处理此事件，需根据 [isEnd] 指定的选区边缘，按 [granularity] 移动对应的选区边缘。

## 构造函数

### new

```dart
const GranularlyExtendSelectionEvent({
  required bool forward,
  required bool isEnd,
  required TextGranularity granularity,
})
```

创建一个 [GranularlyExtendSelectionEvent]。

## 实例属性

### forward

是否向前扩展选区。

### granularity

选区扩展所使用的粒度。

### isEnd

此事件是否正在更新选区的结束边缘。
