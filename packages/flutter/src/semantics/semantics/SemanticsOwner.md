---
title: SemanticsOwner
slug: SemanticsOwner-class
---

Owns [SemanticsNode] objects and notifies listeners of changes to the render tree semantics.

To listen for semantic updates, call [SemanticsBinding.ensureSemantics] or [PipelineOwner.ensureSemantics] to obtain a [SemanticsHandle]. This will create a [SemanticsOwner] if necessary.

## 构造函数

### new

```dart
SemanticsOwner({required SemanticsUpdateCallback onSemanticsUpdate})
```

Creates a [SemanticsOwner] that manages zero or more [SemanticsNode] objects.

## 实例属性

### onSemanticsUpdate
The [onSemanticsUpdate] callback is expected to dispatch [SemanticsUpdate]s to the [FlutterView] that is associated with this [PipelineOwner] and/or [SemanticsOwner].

A [SemanticsOwner] calls [onSemanticsUpdate] during [sendSemanticsUpdate] after the [SemanticsUpdate] has been build, but before the [SemanticsOwner]'s listeners have been notified.

### rootSemanticsNode
no setter
The root node of the semantics tree, if any.

If the semantics tree is empty, returns null.

## 实例方法

### getSemanticsNode

```dart
SemanticsNode? getSemanticsNode(int id)
```

Returns the [SemanticsNode] with the given [id], if any.

### performAction

```dart
void performAction(int id, SemanticsAction action, [Object? args])
```

Asks the [SemanticsNode] with the given id to perform the given action.

If the [SemanticsNode] has not indicated that it can perform the action, this function does nothing.

If the given `action` requires arguments they need to be passed in via the `args` parameter.

### performActionAt

```dart
void performActionAt(
  Offset position,
  SemanticsAction action, [
  Object? args,
])
```

Asks the [SemanticsNode] at the given position to perform the given action.

If the [SemanticsNode] has not indicated that it can perform the action, this function does nothing.

If the given `action` requires arguments they need to be passed in via the `args` parameter.

### sendSemanticsUpdate

```dart
void sendSemanticsUpdate()
```

Update the semantics using [onSemanticsUpdate].

