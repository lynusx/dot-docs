---
title: ButtonSegment
slug: ButtonSegment-class
---

Data describing a segment of a [SegmentedButton].

## 构造函数

### new

```dart
const ButtonSegment({
  required T value,
  Widget? icon,
  Widget? label,
  String? tooltip,
  bool enabled = true,
})
```

Construct a [ButtonSegment].

One of [icon] or [label] must be non-null.

## 实例属性

### enabled

Determines if the segment is available for selection.

### icon

Optional icon displayed in the segment.

### label

Optional label displayed in the segment.

### tooltip

Optional tooltip for the segment

### value

Value used to identify the segment.

This value must be unique across all segments in a [SegmentedButton].
