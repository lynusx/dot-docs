---
title: SingleActivator
slug: SingleActivator-class
---

由单个按键与修饰键组成的快捷键组合。

[SingleActivator] 实现了典型的快捷键，例如：

- ArrowLeft
- Shift + Delete
- Control + Alt + Meta + Shift + A

更具体地说，它创建的快捷键组合由一个 [trigger] 键，以及零个、部分或全部四种修饰键（control、shift、alt、meta）组成。满足以下条件时，该快捷键即被激活：

- 传入的事件是 [trigger] 键的按下事件。
- 若 [control] 为 true，则至少要按住一个 control 键，否则不能按住任何 control 键。
- [alt]、[shift] 和 [meta] 键的条件与此类似。

这与大多数操作系统的典型行为一致，其处理修饰键的方式与 [LogicalKeySet] 有以下不同：

- [SingleActivator] 允许在触发快捷键时按下额外的非修饰键。例如，在按住 ControlLeft *以及 A 键*的同时按下 X 键，仍会被 `SingleActivator(LogicalKeyboardKey.keyX, control: true)` 接受。
- [SingleActivator] 不将修饰键视为 trigger 键。例如，在按住 X 键的同时按下 ControlLeft *不会*激活 `SingleActivator(LogicalKeyboardKey.keyX, control: true)`。

另请参阅：

- [CharacterActivator]，一种表示会产生指定字符（例如问号）的按键组合的 activator。

## 构造函数

### new

```dart
const SingleActivator(
  LogicalKeyboardKey trigger, {
  bool control = false,
  bool shift = false,
  bool alt = false,
  bool meta = false,
  LockState numLock = LockState.ignored,
  bool includeRepeats = true,
})
```

在按住修饰键的同时按下 [trigger] 键时触发。

[trigger] 应为在所有修饰键之后按下的非修饰键，例如 `Ctrl+C` 中的 [LogicalKeyboardKey.keyC]，它不能是修饰键（无论区分左右侧与否）。

[control]、[shift]、[alt] 和 [meta] 标志分别表示对应的修饰键需要被按住（true）还是需要被释放（false），默认均为 false。

默认情况下，该 activator 会在所有针对 [trigger] 键的 [KeyDownEvent] 事件上进行检查。若 [includeRepeats] 为 false，则只考虑不属于 [KeyRepeatEvent] 的 [trigger] 键事件。

{@tool dartpad}
在下面的示例中，快捷键 `Control + C` 会使计数器增加：

** See code in examples/api/lib/widgets/shortcuts/single_activator.0.dart **
{@end-tool}

## 实例属性

### alt

是否需要按住一个（或两个）alt 键才能使 [trigger] 触发该快捷键。

默认为 false，表示接收到事件时所有 Alt 键都必须处于释放状态才能触发快捷键。若为 true，则必须按下一个或两个 Alt 键。

另请参阅：

- [LogicalKeyboardKey.altLeft]、[LogicalKeyboardKey.altRight]。

### control

是否需要按住一个（或两个）control 键才能使 [trigger] 触发该快捷键。

默认为 false，表示接收到事件时所有 Control 键都必须处于释放状态才能触发快捷键。若为 true，则必须按下一个或两个 Control 键。

另请参阅：

- [LogicalKeyboardKey.controlLeft]、[LogicalKeyboardKey.controlRight]。

### includeRepeats

该 activator 是否接受 [trigger] 键的重复事件。

若 [includeRepeats] 为 true，则该 activator 会在所有针对 [trigger] 键的 [KeyDownEvent] 或 [KeyRepeatEvent] 上进行检查。若 [includeRepeats] 为 false，则只考虑属于 [KeyDownEvent] 的 [trigger] 键事件。

### meta

是否需要按住一个（或两个）meta 键才能使 [trigger] 触发该快捷键。

默认为 false，表示接收到事件时所有 Meta 键都必须处于释放状态才能触发快捷键。若为 true，则必须按下一个或两个 Meta 键。

另请参阅：

- [LogicalKeyboardKey.metaLeft]、[LogicalKeyboardKey.metaRight]。

### numLock

是否需要检查 NumLock 键状态才能使 [trigger] 触发该快捷键。

默认为 [LockState.ignored]，表示接收到事件时会忽略 NumLock 状态。若为 [LockState.locked]，则 NumLock 键必须处于锁定状态；若为 [LockState.unlocked]，则 NumLock 键必须处于解锁状态。

另请参阅：

- [LogicalKeyboardKey.numLock]。

### shift

是否需要按住一个（或两个）shift 键才能使 [trigger] 触发该快捷键。

默认为 false，表示接收到事件时所有 Shift 键都必须处于释放状态才能触发快捷键。若为 true，则必须按下一个或两个 Shift 键。

另请参阅：

- [LogicalKeyboardKey.shiftLeft]、[LogicalKeyboardKey.shiftRight]。

### trigger

该快捷键中，在所有修饰键之后按下以触发该快捷键的非修饰键。

例如，对于 `Control + C`，[trigger] 应为 [LogicalKeyboardKey.keyC]。

## 实例方法

### debugDescribeKeys

```dart
String debugDescribeKeys()
```

override
返回该按键组合的简短可读描述。

供调试模式下用于日志记录。在发布模式下，[debugDescribeKeys] 返回空字符串。
