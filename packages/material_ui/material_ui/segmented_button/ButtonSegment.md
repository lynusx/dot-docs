---
title: ButtonSegment
slug: ButtonSegment-class
---

描述 [SegmentedButton] 中一个分段的数据。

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

构造一个 [ButtonSegment]。

[icon] 和 [label] 必须有一个非空。

## 实例属性

### enabled

决定此分段是否可供选择。

### icon

在此分段中显示的可选图标。

### label

在此分段中显示的可选标签。

### tooltip

此分段的可选工具提示。

### value

用于标识此分段的值。

此值在 [SegmentedButton] 的所有分段中必须唯一。
