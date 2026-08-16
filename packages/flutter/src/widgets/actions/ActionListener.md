---
title: ActionListener
slug: ActionListener-class
---

一个辅助组件，用于确保动作上的监听器被正确移除。

[Action] 类上的监听器在被销毁时，必须通过 [Action.removeActionListener] 移除其监听回调。此组件通过为 [listener] 和 [Action] 之间的连接提供一个生命周期，并在组件生命周期的正确时机处理 [listener] 的添加与移除，从而帮助完成这项工作。

如果要在组件层级结构中监听某个 [Action]，应使用此组件。如果在组件上下文之外使用 [Action]，则必须自行调用 removeListener。

{@tool dartpad}
本示例展示了 ActionListener 如何在组件生命周期中处理 [listener] 的添加与移除。

** See code in examples/api/lib/widgets/actions/action_listener.0.dart **
{@end-tool}

## 构造函数

### new

```dart
const ActionListener({
  Key? key,
  required ActionListenerCallback listener,
  required Action<Intent> action,
  required Widget child,
})
```

创建一个 const 的 [ActionListener]。

## 实例属性

### action

回调将要注册到的那个 [Action]。

### child

{@macro flutter.widgets.ProxyWidget.child}

### listener

要注册到 [action] 上的 [ActionListenerCallback] 回调。
