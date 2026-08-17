---
title: TextEditingDeltaInsertion
slug: TextEditingDeltaInsertion-class
---

一种结构，表示在编辑状态的某个偏移量处插入单个字符或一段连续字符序列的操作。

## 构造函数

### new

```dart
const TextEditingDeltaInsertion({
  required String oldText,
  required String textInserted,
  required int insertionOffset,
  required TextSelection selection,
  required TextRange composing,
})
```

为编辑状态的某次变更创建一个插入增量。

{@template flutter.services.TextEditingDelta.optIn}
另请参阅：

- [TextInputConfiguration]，若要让 [DeltaTextInputClient] 选择接收 [TextEditingDelta]，必须将 [TextInputConfiguration.enableDeltaModel] 设为 true。
  {@endtemplate}

## 实例属性

### insertionOffset

[oldText] 中插入操作开始的偏移量。

### textInserted

被插入到 [oldText] 中的文本。
