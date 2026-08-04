---
title: LocalKey
slug: LocalKey-class
---

A key that is not a [GlobalKey].

Keys must be unique amongst the [Element]s with the same parent. By contrast, [GlobalKey]s must be unique across the entire app.

See also:

- [Widget.key], which discusses how widgets use keys.

## 构造函数

### new

```dart
const LocalKey()
```

This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

