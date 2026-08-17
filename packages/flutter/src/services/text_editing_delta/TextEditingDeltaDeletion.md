---
title: TextEditingDeltaDeletion
slug: TextEditingDeltaDeletion-class
---

一种结构，表示编辑状态中删除单个字符或一段连续字符序列的操作。

## 构造函数

### new

```dart
const TextEditingDeltaDeletion({
  required String oldText,
  required TextRange deletedRange,
  required TextSelection selection,
  required TextRange composing,
})
```

为编辑状态的某次变更创建一个删除增量。

{@macro flutter.services.TextEditingDelta.optIn}

## 实例属性

### deletedRange

[oldText] 中被删除的范围。

### textDeleted

no setter
[oldText] 中被删除的文本。
