---
title: HasNextIterator
slug: HasNextIterator-class
---

[Iterator] 的包装类，提供 Dart 1.0 之前的迭代器接口。

不应在新代码中使用此类。

[HasNextIterator] 类包装一个 [Iterator]，并提供使用 [hasNext] 和 [next] 遍历对象的方法。

[HasNextIterator] 未实现 [Iterator] 接口。

此类旨在帮助从早期使用 [hasNext] 和 [next] 的接口迁移到当前的 [Iterator] 接口。该 API 变更发生在 Dart 1.0 版本中。此类的其他用法都应迁移为直接使用当前的 API，例如使用一个单独的变量缓存 [Iterator.moveNext] 的结果，以便可以多次检查 [hasNext]。

## 实例属性

### hasNext

无 setter
该迭代器是否还有下一个元素。

在调用 [next] 之前应先检查此值是否为 `true`。

## 实例方法

### next

```dart
E next()
```

提供该可迭代对象的下一个元素，并越过该元素。

只能在 [hasNext] 为 `true` 时使用。调用此方法后，[hasNext] 的值可能会发生变化。
