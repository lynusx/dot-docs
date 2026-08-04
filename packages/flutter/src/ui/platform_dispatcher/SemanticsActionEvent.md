---
title: SemanticsActionEvent
slug: SemanticsActionEvent-class
---

An event to request a [SemanticsAction] of [type] to be performed on the [SemanticsNode] identified by [nodeId] owned by the [FlutterView] identified by [viewId].

Used by [SemanticsBinding.performSemanticsAction].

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

Creates a [SemanticsActionEvent].

## 实例属性

### arguments
Optional arguments for the action.

### nodeId
The id of the [SemanticsNode] on which the action is to be performed.

### type
The type of action to be performed.

### viewId
The id of the [FlutterView] the [SemanticsNode] identified by [nodeId] is associated with.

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

Create a clone of the [SemanticsActionEvent] but with provided parameters replaced.

