---
title: PageMetrics
slug: PageMetrics-class
---

Metrics for a [PageView].

The metrics are available on [ScrollNotification]s generated from [PageView]s.

## 构造函数

### new

```dart
PageMetrics({
  required double? minScrollExtent,
  required double? maxScrollExtent,
  required double? pixels,
  required double? viewportDimension,
  required AxisDirection axisDirection,
  required double viewportFraction,
  required double devicePixelRatio,
})
```

Creates an immutable snapshot of values associated with a [PageView].

## 实例属性

### page
no setter
The current page displayed in the [PageView].

### viewportFraction
The fraction of the viewport that each page occupies.

Used to compute [page] from the current [pixels].

