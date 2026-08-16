---
title: UndoHistory
slug: UndoHistory-class
---

为 [ValueNotifier] 提供撤销/重做能力。

监听 [value]，并保存用于撤销/重做的相关值。由于 Flutter 各桌面平台之间存在细微差异，保存值的节奏是对多种硬件键盘在这些平台上原生行为的最佳近似还原。

监听键盘的撤销/重做快捷键，当触发的快捷键会影响 [value] 的状态时调用 [onTriggered]。

[child] 必须在 [focusNode] 上管理焦点，例如使用 [TextField] 或 [Focus] 组件。

## 构造函数

### new

```dart
const UndoHistory({
  Key? key,
  bool Function(T? oldValue, T newValue)? shouldChangeUndoStack,
  required ValueNotifier<T> value,
  required void Function(T value) onTriggered,
  required FocusNode focusNode,
  T Function(T value)? undoStackModifier,
  UndoHistoryController? controller,
  required Widget child,
})
```

创建一个 [UndoHistory] 实例。

## 实例属性

### child

[UndoHistory] 的子组件。

### controller

{@template flutter.widgets.undoHistory.controller}
控制撤销状态。

如果为 null，此组件会创建自己的 [UndoHistoryController]。
{@endtemplate}

### focusNode

用于监听焦点变化以设置该元素初始撤销状态的 [FocusNode]。

### onTriggered

当撤销或重做导致状态发生变化时调用。

如果撤销/重做前后状态保持不变，则不会调用此方法。例如，在没有可重做内容时收到一次重做操作，不会调用此方法。

此方法执行期间对 [value] 的更改不会被记录到撤销栈中。例如，[TextInputFormatter] 可能会改变撤销栈中记录的值，但这个新值不会被记录，因为那样会清除重做历史。

### shouldChangeUndoStack

在检查一次值变化是否应被推入撤销栈时调用。

### undoStackModifier

在一个新条目被推入撤销栈之前调用。

此方法返回的值会被推入栈中，取代原始值。

如果为 null，则始终将原始值推入栈中。

### value

需要随时间跟踪的值。
