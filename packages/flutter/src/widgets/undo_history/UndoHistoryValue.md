---
title: UndoHistoryValue
slug: UndoHistoryValue-class
---

表示当前撤销栈是否可以撤销或重做。

## 构造函数

### new

```dart
const UndoHistoryValue({bool canUndo = false, bool canRedo = false})
```

创建一个表示当前撤销栈是否可以撤销或重做的值。

[canUndo] 和 [canRedo] 参数必须有值，但默认为 false。

## 静态属性

### empty

对应一个既不能撤销也不能重做的撤销栈的值。

## 实例属性

### canRedo

当前撤销栈是否可以执行重做操作。

### canUndo

当前撤销栈是否可以执行撤销操作。
