---
title: UpdateSelectionIntent
slug: UpdateSelectionIntent-class
---

一个 [Intent]，代表用户尝试更改输入框中选区的交互操作。

## 构造函数

### new

```dart
const UpdateSelectionIntent(
  TextEditingValue currentTextEditingValue,
  TextSelection newSelection,
  SelectionChangedCause cause,
)
```

创建一个 [UpdateSelectionIntent]。

## 实例属性

### cause

{@macro flutter.widgets.TextEditingIntents.cause}

### currentTextEditingValue

该 [Intent] 对应的 action 应作用于的 [TextEditingValue]。

### newSelection

输入框应采用的新 [TextSelection]。
