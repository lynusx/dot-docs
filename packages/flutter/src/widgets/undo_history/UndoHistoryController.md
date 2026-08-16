---
title: UndoHistoryController
slug: UndoHistoryController-class
---

撤销历史的控制器，例如用于可编辑文本字段。

每当 [UndoHistory] 组件所跟踪的底层值发生变化时，该组件会更新 [value]，控制器则会通知它的监听者。监听者随后可以读取该值的 canUndo 和 canRedo 属性，判断 [undo] 或 [redo] 是否可用。

该控制器还提供 [undo] 和 [redo] 方法来修改撤销历史。

{@tool dartpad}
此示例创建了一个带 [UndoHistoryController] 的 [TextField]，提供了撤销和重做按钮。

** See code in examples/api/lib/widgets/undo_history/undo_history_controller.0.dart **
{@end-tool}

另请参阅：

- [EditableText]，它使用了 [UndoHistory] 组件，并允许通过 [UndoHistoryController] 控制其底层历史。

## 构造函数

### new

```dart
UndoHistoryController({UndoHistoryValue? value})
```

为 [UndoHistory] 组件创建一个控制器。

## 实例属性

### onRedo

通知监听者 [redo] 已被调用。

### onUndo

通知监听者 [undo] 已被调用。

## 实例方法

### redo

```dart
void redo()
```

将栈上的值更新为下一个值。

### undo

```dart
void undo()
```

将栈上的值恢复为上一个值。
