---
title: UniqueKey
slug: UniqueKey-class
---

A key that is only equal to itself.

This cannot be created with a const constructor because that implies that all instantiated keys would be the same instance and therefore not be unique.

## 构造函数

### new

```dart
UniqueKey()
```

Creates a key that is equal only to itself.

The key cannot be created with a const constructor because that implies that all instantiated keys would be the same instance and therefore not be unique.

