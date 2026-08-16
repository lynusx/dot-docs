---
title: ShortcutActivator
slug: ShortcutActivator-class
---

用于定义触发快捷键所需按键组合的接口。

[ShortcutActivator] 由 [Shortcuts] 组件使用，并映射到 [Intent]——即该按键组合应触发的预期行为。当 [Shortcuts] 组件收到按键事件时，其 [ShortcutManager] 会查找第一个匹配的 [ShortcutActivator]，并发出对应的 [Intent]，该 Intent 可能会根据 [Actions] 组件层级中的定义触发某个操作。关于快捷键-操作机制及其用法的详细介绍，参见 [Actions]。

匹配的 [ShortcutActivator] 按以下方式查找：

- 找出所有已注册的、其 [triggers] 包含传入事件的 [ShortcutActivator]。
- 在上述列表中，按插入顺序找到第一个 [accepts] 返回 true 的 activator。

另请参阅：

- [SingleActivator]，表示单个按键与修饰键（control、shift、alt、meta）组合的实现。
- [CharacterActivator]，表示会产生指定字符（例如问号）的按键组合的实现。
- [LogicalKeySet]，要求同时按下一个或多个 [LogicalKeyboardKey] 的实现。应尽量优先使用 [SingleActivator]。

## 构造函数

### new

```dart
const ShortcutActivator()
```

抽象 const 构造函数。该构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

## 静态方法

### isActivatedBy

```dart
bool isActivatedBy(ShortcutActivator activator, KeyEvent event)
```

若给定事件与当前 [HardwareKeyboard] 状态会使该 [ShortcutActivator] 被激活，则返回 true。

## 实例属性

### triggers

无 setter
一个可选属性，用于提供所有可能作为触发该快捷键的最终事件的按键。

例如，对于 `Ctrl-A`，[LogicalKeyboardKey.keyA] 是唯一的 trigger，而 [LogicalKeyboardKey.control] 不是，因为该快捷键只应在 KeyA 于 Ctrl _之后_ 按下时生效，而不是之前。而对于 `Ctrl-A-E`，KeyA 和 KeyE 都应作为 trigger，因为两者中的任意一个都可以触发该快捷键。

若提供了该属性，trigger 键可以作为传入事件的一级过滤条件以优化查找，因为 [Intent] 是按 trigger 键存储和索引在 [Map] 中的。是否忽略 trigger 由该接口的具体实现方决定。

子类应确保该方法的返回值在对象的整个生命周期内保持不变。

该方法也可能返回 null，表示该 activator 将所有按键都声明为 trigger 键。[triggers] 返回 null 的 activator 会在每个事件上都用 [accepts] 进行测试。由于这会变成线性搜索，数量过多可能影响性能，因此应尽量返回非空的 [triggers]。

## 实例方法

### accepts

```dart
bool accepts(KeyEvent event, HardwareKeyboard state)
```

在已确认 `event` 是触发事件的前提下，判断该触发 `event` 以及事件发生时的键盘 `state` 是否满足所需条件。

例如，对于 `Ctrl-A`，需要检查该事件是否为 [KeyDownEvent]、左右两侧 Ctrl 键中是否有一个被按下，以及 Shift 键、Alt 键、Meta 键是否都未被按下；无需检查 KeyA 是否被按下，因为这一点已经得到保证。

作为一种可能的性能优化，鼓励（但不强制要求）该函数的实现方在进行更复杂的处理前，先检查 [triggers] 成员（若非空）是否包含该事件的逻辑键。

该方法不得对 `state` 产生任何副作用，通常只用于查询 [HardwareKeyboard.logicalKeysPressed] 是否包含某个键。

另请参阅：

- [LogicalKeyboardKey.collapseSynonyms]，在不关心左右侧差异时，用于帮助判断某个修饰键是否被按下。

### debugDescribeKeys

```dart
String debugDescribeKeys()
```

返回该按键集合的简短可读描述。

供调试模式下用于日志记录。
