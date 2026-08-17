---
title: TextEditingDeltaReplacement
slug: TextEditingDeltaReplacement-class
---

一种结构，表示用一段新文本序列替换一段字符范围的操作。

## 构造函数

### new

```dart
const TextEditingDeltaReplacement({
  required String oldText,
  required String replacementText,
  required TextRange replacedRange,
  required TextSelection selection,
  required TextRange composing,
})
```

为编辑状态的某次变更创建一个替换增量。

被替换的范围可能因替换文本的不同而扩大或缩小。

替换操作可能发生在自动更正、输入建议，或某个选区被单个字符替换等场景中。

{@macro flutter.services.TextEditingDelta.optIn}

## 实例属性

### replacedRange

[oldText] 中被替换的范围。

### replacementText

用于替换 [oldText] 中 [replacedRange] 部分的新文本。

### textReplaced

no setter
[oldText] 中被替换掉的原始文本。
