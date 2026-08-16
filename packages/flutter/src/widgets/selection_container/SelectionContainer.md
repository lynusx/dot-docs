---
title: SelectionContainer
slug: SelectionContainer-class
---

一个容器，用于处理子树中 [Selectable] 的 [SelectionEvent]。

当需要为一组 [Selectable] 自定义选择行为时，这个组件会很有用。

该容器的状态本身是一个单独的可选择对象（selectable），如果提供了 [registrar]，就会向其注册自身；否则，会向从上下文中获取的 [SelectionRegistrar] 注册。可以考虑使用 [SelectionArea] 组件来提供根注册器（root registrar）。

该容器处理来自已注册 [SelectionRegistrar] 的 [SelectionEvent]，并将这些事件委托给 [delegate]。

该组件使用 [SelectionRegistrarScope]，将 [delegate] 作为子树的 [SelectionRegistrar] 来收集 [Selectable]，该容器收到的 [SelectionEvent] 会通过该委托的 [SelectionHandler] API 发送给 [delegate]。

{@tool dartpad}
此示例演示了如何创建一个 [SelectionContainer]，使其只允许全选或不选，不支持部分选择。

** See code in examples/api/lib/material/selection_container/selection_container.0.dart **
{@end-tool}

另请参阅：

- [SelectableRegion]，其中概述了整个选择系统。
- [SelectionContainer.disabled]，用于为某个子树禁用选择功能。

## 构造函数

### new

```dart
const SelectionContainer({
  Key? key,
  SelectionRegistrar? registrar,
  required SelectionContainerDelegate? delegate,
  required Widget child,
})
```

创建一个选择容器，用于收集子树中的 [Selectable]。

如果未提供 [registrar]，该选择容器会转而从上下文中获取 [SelectionRegistrar]。

### disabled

```dart
const SelectionContainer.disabled({Key? key, required Widget child})
```

创建一个为子树禁用选择功能的选择容器。

{@tool dartpad}
此示例演示了如何为 SelectionArea 下的一个 Text 禁用选择功能。

** See code in examples/api/lib/material/selection_container/selection_container_disabled.0.dart **
{@end-tool}

## 静态方法

### maybeOf

```dart
SelectionRegistrar? maybeOf(BuildContext context)
```

获取该 [BuildContext] 最近的祖先 [SelectionRegistrar]。

如果返回 null，说明要么该 [BuildContext] 上方没有 [SelectionContainer]，要么最近的 [SelectionContainer] 未启用。

## 实例属性

### child

{@macro flutter.widgets.ProxyWidget.child}

### delegate

发送给该选择容器的 [SelectionEvent] 所对应的委托。

子树中的 [Selectable] 会通过 [SelectionRegistrar] API 添加到该委托或从中移除。

该委托负责更新该组件下各个可选择对象的选择状态。

### registrar

该容器所注册到的 [SelectionRegistrar]。

如果为 null，该组件会从当前上下文中获取 [SelectionRegistrar]。
