---
title: SelectParagraphSelectionEvent
slug: SelectParagraphSelectionEvent-class
---

选中该位置所在的整个段落。

此事件可作为三击选择操作的结果发送。

## 构造函数

### new

```dart
const SelectParagraphSelectionEvent({
  required Offset globalPosition,
  bool absorb = false,
})
```

在 [globalPosition] 处创建一个选择段落事件。

## 实例属性

### absorb

接收此事件的 selectable 是否应被并入外层段落。

### globalPosition

选择段落所在位置的全局坐标。
