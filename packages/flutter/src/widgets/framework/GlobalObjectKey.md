---
title: GlobalObjectKey
slug: GlobalObjectKey-class
---

从用作其值的对象获取自身标识的全局键（global key）。

用于将一个组件的标识与用来生成该组件的对象的标识绑定在一起。

为同一个对象创建的任何 [GlobalObjectKey] 都会相互匹配。

如果该对象不是私有的，那么就可能发生冲突：独立的组件在树的不同位置将同一个对象复用作它们的 [GlobalObjectKey] 值，从而导致全局键冲突。要避免这个问题，可以创建一个私有的 [GlobalObjectKey] 子类，例如：

```dart
class _MyKey extends GlobalObjectKey {
  const _MyKey(super.value);
}
```

由于键的 [runtimeType] 是其标识的一部分，这样即使两个键拥有相同的值，也能避免与其他 [GlobalObjectKey] 发生冲突。

## 构造函数

### new

```dart
const GlobalObjectKey(Object value)
```

创建一个全局键，其 [operator==] 通过对 [value] 使用 [identical] 来实现。

## 实例属性

### value

该对象的标识决定了此键的 [operator==] 行为。
