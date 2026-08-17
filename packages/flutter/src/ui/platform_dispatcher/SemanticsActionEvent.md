---
title: SemanticsActionEvent
slug: SemanticsActionEvent-class
---

一个事件，请求在由 [viewId] 标识的 [FlutterView] 所拥有的、由 [nodeId] 标识的 [SemanticsNode] 上执行类型为 [type] 的 [SemanticsAction]。

由 [SemanticsBinding.performSemanticsAction] 使用。

## 构造函数

### new

```dart
const SemanticsActionEvent({
  required SemanticsAction type,
  required int viewId,
  required int nodeId,
  Object? arguments,
})
```

创建一个 [SemanticsActionEvent]。

## 实例属性

### arguments

该操作的可选参数。

### nodeId

要在其上执行该操作的 [SemanticsNode] 的 id。

### type

要执行的操作类型。

### viewId

由 [nodeId] 标识的 [SemanticsNode] 所关联的 [FlutterView] 的 id。

## 实例方法

### copyWith

```dart
SemanticsActionEvent copyWith({
  SemanticsAction? type,
  int? viewId,
  int? nodeId,
  Object? arguments = _noArgumentPlaceholder,
})
```

创建此 [SemanticsActionEvent] 的一个克隆，并替换提供的参数。
