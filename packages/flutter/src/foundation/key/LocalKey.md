---
title: LocalKey
slug: LocalKey-class
---

一种不是 [GlobalKey] 的键。

在拥有相同父节点的 [Element] 之间，键必须是唯一的；相比之下，[GlobalKey] 则必须在整个应用范围内唯一。

另请参阅：

- [Widget.key]，讨论了组件如何使用键。

## 构造函数

### new

```dart
const LocalKey()
```

此构造函数使子类能够提供 const 构造函数，以便在 const 表达式中使用。
