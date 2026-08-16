---
title: CharacterActivator
slug: CharacterActivator-class
---

一种由产生特定字符的按键事件触发的快捷键组合。

按键与修饰键组合时通常会产生不同的字符。例如，用户可能希望通过按下问号键（'?'）来打开帮助菜单，但并没有哪个逻辑键直接代表问号。虽然在美式键盘上 'Shift+Slash' 会产生 '?' 字符，但它的逻辑键仍被视为 Slash 键，在这种情况下硬编码 'Shift+Slash' 对其他键盘布局并不友好。

例如，`CharacterActivator('?')` 会在按键组合产生问号时触发——在美式键盘上是 'Shift+Slash'，而在法式键盘上是 'Shift+Comma'。

{@tool dartpad}
在下面的示例中，当按键组合产生问号时会显示 [SnackBar]：

** See code in examples/api/lib/widgets/shortcuts/character_activator.0.dart **
{@end-tool}

[alt]、[control] 和 [meta] 标志分别表示对应的修饰键需要被按住（true）还是需要被释放（false），默认均为 false。由于 Shift 键会影响最终产生的字符，[CharacterActivator] 无法检测 Shift 键，只要按键事件产生了正确的字符，无论是否按下了 Shift 键都会被接受。

默认情况下，activator 会在所有针对 [character] 的 [KeyDownEvent] 或 [KeyRepeatEvent] 上进行检查（同时结合所要求的修饰键）。若 `includeRepeats` 为 false，则只考虑属于 [KeyDownEvent] 的 [character] 事件。

{@template flutter.widgets.shortcuts.CharacterActivator.alt}
在 macOS 和 iOS 上，[alt] 标志表示 Option 键（⌥）被按下。由于 Option 键会影响这些平台上生成的字符，在这些平台上定义 [CharacterActivator] 可能不太直观。

例如，若你希望快捷键在按下 Option+s（⌥-s）时触发，且实际意图是在产生字符 'ß' 时触发，应使用 `CharacterActivator('ß')` 或 `CharacterActivator('ß', alt: true)`，而不是 `CharacterActivator('s', alt: true)`。这是因为 `CharacterActivator('s', alt: true)` 永远不会触发，因为按住 Option 键时无法产生 's' 字符。

若你的意图是在按下 Option+s（⌥-s）时触发快捷键，而不论实际产生了什么字符，更好的做法是使用 [SingleActivator]，例如 `SingleActivator(LogicalKeyboardKey.keyS, alt: true)`。
{@endtemplate}

另请参阅：

- [SingleActivator]，一种表示单个按键与修饰键组合的 activator，例如 `Ctrl+C` 或 `Ctrl-Right Arrow`。

## 构造函数

### new

```dart
const CharacterActivator(
  String character, {
  bool alt = false,
  bool control = false,
  bool meta = false,
  bool includeRepeats = true,
})
```

在按键事件产生给定字符时触发。

## 实例属性

### alt

是否需要按住一个（或两个）Alt 键才能使 [character] 触发该快捷键。

默认为 false，表示接收到事件时所有 Alt 键都必须处于释放状态才能触发快捷键。若为 true，则必须按下一个或两个 Alt 键。

{@macro flutter.widgets.shortcuts.CharacterActivator.alt}

另请参阅：

- [LogicalKeyboardKey.altLeft]、[LogicalKeyboardKey.altRight]。

### character

触发该快捷键的字符。

通常是单字符字符串，例如 '?' 或 'œ'，不过 [CharacterActivator] 并不检查 [character] 的长度，也不检查它是否真的能被任何按键组合匹配到。它是区分大小写的，因为 [character] 是直接用 `==` 与平台报告的字符进行比较的。

另请参阅：

- [KeyEvent.character]，按键事件的字符。

### control

是否需要按住一个（或两个）Control 键才能使 [character] 触发该快捷键。

默认为 false，表示接收到事件时所有 Control 键都必须处于释放状态才能触发快捷键。若为 true，则必须按下一个或两个 Control 键。

另请参阅：

- [LogicalKeyboardKey.controlLeft]、[LogicalKeyboardKey.controlRight]。

### includeRepeats

该 activator 是否接受 [character] 的重复事件。

若 [includeRepeats] 为 true，则该 activator 会在所有针对 [character] 的 [KeyDownEvent] 和 [KeyRepeatEvent] 上进行检查。若 [includeRepeats] 为 false，则只考虑属于 [KeyDownEvent] 的 [character] 事件。

### meta

是否需要按住一个（或两个）Meta 键才能使 [character] 触发该快捷键。

默认为 false，表示接收到事件时所有 Meta 键都必须处于释放状态才能触发快捷键。若为 true，则必须按下一个或两个 Meta 键。

另请参阅：

- [LogicalKeyboardKey.metaLeft]、[LogicalKeyboardKey.metaRight]。
