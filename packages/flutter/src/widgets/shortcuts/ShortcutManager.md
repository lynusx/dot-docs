---
title: ShortcutManager
slug: ShortcutManager-class
---

由 [Shortcuts] 用于处理按键事件的键盘快捷键绑定管理器。

可以通过（[addListener]/[removeListener]）监听该管理器，以在快捷键发生变化时接收变更通知。

通常情况下，[Shortcuts] 组件会提供自己的管理器，但在需要覆盖默认快捷键管理器行为的少见情况下，可以提供一个 [ShortcutManager] 的子类。

## 构造函数

### new

```dart
ShortcutManager({
  Map<ShortcutActivator, Intent> shortcuts =
      const <ShortcutActivator, Intent>{},
  bool modal = false,
})
```

构造一个 [ShortcutManager]。

## 实例属性

### modal

若为 true，则 [ShortcutManager] 不会将其未处理的按键传递给作为其祖先的任何按键处理组件。

将 [modal] 设置为 true 会阻止传给该管理器的任何按键事件被传递给任何祖先管理器，即使该按键并未出现在 [shortcuts] 映射中。

将 [modal] 设置为 true 的实际效果是：若某按键不存在于快捷键映射中，[handleKeypress] 将返回 [KeyEventResult.skipRemainingHandlers]，而不是返回 [KeyEventResult.ignored]。

### shortcuts

无 setter
返回快捷键映射表。

当该映射发生变化时，该管理器的监听器会收到通知。

不应修改返回的映射表。

## 实例方法

### handleKeypress

```dart
KeyEventResult handleKeypress(BuildContext context, KeyEvent event)
```

在给定的 `context` 中处理按键按下事件 `event`。

若找到匹配的按键映射，则会使用 [shortcuts] 映射中 [ShortcutActivator] 所激活的 [Intent]，以及当前聚焦组件的上下文（来自 [FocusManager.primaryFocus]）来调用相应的操作。

若调用了某个操作，则返回 [KeyEventResult.handled]；否则，若 [modal] 为 true，或者该按键映射到一个 [DoNothingAction.consumesKey] 为 false 的 [DoNothingAction]，则返回 [KeyEventResult.skipRemainingHandlers]；其余所有情况均返回 [KeyEventResult.ignored]。

要使某个操作被调用（并返回 [KeyEventResult.handled]），必须满足：某个 [ShortcutActivator] 接受给定的 [KeyEvent]、该 activator 被映射到某个 [Intent]、该 [Intent] 被映射到某个 [Action]，且该 [Action] 已启用。
