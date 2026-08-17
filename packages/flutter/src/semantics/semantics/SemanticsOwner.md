---
title: SemanticsOwner
slug: SemanticsOwner-class
---

拥有 [SemanticsNode] 对象，并在渲染树的语义发生变化时通知监听器。

如需监听语义更新，请调用 [SemanticsBinding.ensureSemantics] 或 [PipelineOwner.ensureSemantics] 以获取 [SemanticsHandle]。如有必要，这会创建一个 [SemanticsOwner]。

## 构造函数

### new

```dart
SemanticsOwner({required SemanticsUpdateCallback onSemanticsUpdate})
```

创建一个管理零个或多个 [SemanticsNode] 对象的 [SemanticsOwner]。

## 实例属性

### onSemanticsUpdate

[onSemanticsUpdate] 回调应向与此 [PipelineOwner] 和/或 [SemanticsOwner] 关联的 [FlutterView] 派发 [SemanticsUpdate]。

[SemanticsOwner] 会在 [sendSemanticsUpdate] 期间、[SemanticsUpdate] 构建完成之后，但在通知 [SemanticsOwner] 的监听器之前，调用 [onSemanticsUpdate]。

### rootSemanticsNode

no setter
语义树的根节点（如果存在）。

如果语义树为空，则返回 null。

## 实例方法

### getSemanticsNode

```dart
SemanticsNode? getSemanticsNode(int id)
```

返回具有给定 [id] 的 [SemanticsNode]（如果存在）。

### performAction

```dart
void performAction(int id, SemanticsAction action, [Object? args])
```

要求具有给定 id 的 [SemanticsNode] 执行给定操作。

如果该 [SemanticsNode] 未表明自己能够执行该操作，则此函数不执行任何操作。

如果给定的 `action` 需要参数，则需要通过 `args` 参数传入。

### performActionAt

```dart
void performActionAt(
  Offset position,
  SemanticsAction action, [
  Object? args,
])
```

要求位于给定位置的 [SemanticsNode] 执行给定操作。

如果该 [SemanticsNode] 未表明自己能够执行该操作，则此函数不执行任何操作。

如果给定的 `action` 需要参数，则需要通过 `args` 参数传入。

### sendSemanticsUpdate

```dart
void sendSemanticsUpdate()
```

使用 [onSemanticsUpdate] 更新语义。
