---
title: ObjectKey
slug: ObjectKey-class
---

从用作其值的对象获取自身标识的键（key）。

用于将一个组件的标识与用来生成该组件的对象的标识绑定在一起。

另请参阅：

- [Key]：所有键的基类。
- [Widget.key] 处的讨论：了解更多关于组件如何使用键的信息。

## 构造函数

### new

```dart
const ObjectKey(Object? value)
```

创建一个键，其 [operator==] 通过对 [value] 使用 [identical] 来实现。

## 实例属性

### value

该对象的标识决定了此键的 [operator==] 行为。
