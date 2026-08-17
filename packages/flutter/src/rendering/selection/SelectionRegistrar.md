---
title: SelectionRegistrar
slug: SelectionRegistrar-class
---

一个注册器，用于跟踪子树中的 [Selectable]。

只有向 [SelectionRegistrar] 注册的 [Selectable] 才会被包含在 [SelectableRegion] 中。[Selectable] 一旦注册，就会在 [SelectionHandler.dispatchSelectionEvent] 中接收 [SelectionEvent]。

使用 [SelectionContainer.maybeOf] 可获取构建上下文之上祖先链中最近的 [SelectionRegistrar]。

另请参阅：

- [SelectableRegion]，其中提供了选择系统的概述。
- [SelectionRegistrarScope]，它为子树托管 [SelectionRegistrar]。
- [SelectionRegistrant]，它通过混入将对象自动注册到 [SelectionRegistrar]。

## 实例方法

### add

```dart
void add(Selectable selectable)
```

将 [selectable] 添加到注册器中。

[Selectable] 必须向 [SelectionRegistrar] 注册才能接收选择事件。

### remove

```dart
void remove(Selectable selectable)
```

从注册器中移除 [selectable]。

如果 [Selectable] 从渲染树中被移除，则必须自行取消注册。
