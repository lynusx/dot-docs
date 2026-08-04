---
title: ValueNotifier
slug: ValueNotifier-class
---

A [ChangeNotifier] that holds a single value.

When [value] is replaced with a new value that is **not equal** to the old value as evaluated by the equality operator (`==`), this class notifies its listeners.

## Limitations

Notifications are triggered based on **equality (`==`)**, not on mutations within the value itself. As a result, changes to mutable objects that do not affect their equality will not cause listeners to be notified.

For example, a `ValueNotifier<List<int>>` will not notify listeners when the contents of the existing list are modified in-place; it only notifies when a new value is assigned to the `value` property (i.e. `value = newValue`), where equality is determined by `==`.

Because of this behavior, [ValueNotifier] is best used with immutable data types.

For mutable data types, consider extending [ChangeNotifier] directly and calling [notifyListeners] manually when changes occur.

## 构造函数

### new

```dart
ValueNotifier(T _value)
```

Creates a [ChangeNotifier] that wraps this value.

## 实例属性

### value
override
no setter
The current value stored in this notifier.

When the value is replaced with something that is not equal to the old value as evaluated by the equality operator ==, this class notifies its listeners.

