---
title: CustomSemanticsAction
slug: CustomSemanticsAction-class
---

An identifier of a custom semantics action.

Custom semantics actions can be provided to make complex user interactions more accessible. For instance, if an application has a drag-and-drop list that requires the user to press and hold an item to move it, users interacting with the application using a hardware switch may have difficulty. This can be made accessible by creating custom actions and pairing them with handlers that move a list item up or down in the list.

In Android, these actions are presented in the local context menu. In iOS, these are presented in the radial context menu.

Localization and text direction do not automatically apply to the provided label or hint.

Instances of this class should either be instantiated with const or new instances cached in static fields.

See also:

- [SemanticsProperties], where the handler for a custom action is provided.

## 构造函数

### new

```dart
const CustomSemanticsAction({required String? label})
```

Creates a new [CustomSemanticsAction].

The [label] must not be empty.

### overridingAction

```dart
const CustomSemanticsAction.overridingAction({
  required String? hint,
  required SemanticsAction? action,
})
```

Creates a new [CustomSemanticsAction] that overrides a standard semantics action.

The [hint] must not be empty.

## 静态方法

### getAction

```dart
CustomSemanticsAction? getAction(int id)
```

Get the `action` for a given identifier.

### getIdentifier

```dart
int getIdentifier(CustomSemanticsAction action)
```

Get the identifier for a given `action`.

### resetForTests

```dart
void resetForTests()
```

Resets internal state between tests. Does nothing if asserts are disabled.

## 实例属性

### action
The standard semantics action this action replaces.

### hint
The hint description of this custom semantics action.

### label
The user readable name of this custom semantics action.

