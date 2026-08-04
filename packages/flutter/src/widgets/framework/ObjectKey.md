---
title: ObjectKey
slug: ObjectKey-class
---

A key that takes its identity from the object used as its value.

Used to tie the identity of a widget to the identity of an object used to generate that widget.

See also:

- [Key], the base class for all keys.
- The discussion at [Widget.key] for more information about how widgets use keys.

## 构造函数

### new

```dart
const ObjectKey(Object? value)
```

Creates a key that uses [identical] on [value] for its [operator==].

## 实例属性

### value
The object whose identity is used by this key's [operator==].

