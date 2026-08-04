---
title: GranularlyExtendSelectionEvent
slug: GranularlyExtendSelectionEvent-class
---

Extends the start or end of the selection by a given [TextGranularity].

To handle this event, move the associated selection edge, as dictated by [isEnd], according to the [granularity].

## 构造函数

### new

```dart
const GranularlyExtendSelectionEvent({
  required bool forward,
  required bool isEnd,
  required TextGranularity granularity,
})
```

Creates a [GranularlyExtendSelectionEvent].

## 实例属性

### forward
Whether to extend the selection forward.

### granularity
The granularity for which the selection extend.

### isEnd
Whether this event is updating the end selection edge.

