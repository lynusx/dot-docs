---
title: GlobalObjectKey
slug: GlobalObjectKey-class
---

A global key that takes its identity from the object used as its value.

Used to tie the identity of a widget to the identity of an object used to generate that widget.

Any [GlobalObjectKey] created for the same object will match.

If the object is not private, then it is possible that collisions will occur where independent widgets will reuse the same object as their [GlobalObjectKey] value in a different part of the tree, leading to a global key conflict. To avoid this problem, create a private [GlobalObjectKey] subclass, as in:

```dart
class _MyKey extends GlobalObjectKey {
  const _MyKey(super.value);
}
```

Since the [runtimeType] of the key is part of its identity, this will prevent clashes with other [GlobalObjectKey]s even if they have the same value.

## 构造函数

### new

```dart
const GlobalObjectKey(Object value)
```

Creates a global key that uses [identical] on [value] for its [operator==].

## 实例属性

### value
The object whose identity is used by this key's [operator==].

