---
title: ReplaceTextIntent
slug: ReplaceTextIntent-class
---

一个表示用户尝试修改输入框中当前 [TextEditingValue] 的交互的 [Intent]。

## 构造函数

### new

```dart
const ReplaceTextIntent(
  TextEditingValue currentTextEditingValue,
  String replacementText,
  TextRange replacementRange,
  SelectionChangedCause cause,
)
```

创建一个 [ReplaceTextIntent]。

## 实例属性

### cause

{@macro flutter.widgets.TextEditingIntents.cause}

### currentTextEditingValue

此 [Intent] 的动作应作用于的 [TextEditingValue]。

### replacementRange

[currentTextEditingValue] 中需要被替换的文本范围。

### replacementText

用于替换 [replacementRange] 范围内原文本的新文本。
