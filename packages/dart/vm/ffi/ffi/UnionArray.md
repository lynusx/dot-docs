---
title: UnionArray
slug: UnionArray-extension
---

对 [Union] 的 [Array] 提供带边界检查的索引方法。

## 实例属性

### elements

无设置器（no setter）
此数组字节的列表视图。

其长度和元素（通过索引操作符访问）与该数组本身相同。

## 操作符

### []

```dart
T operator [](int index)
```

此扩展方法必须在类型为 `Pointer<T>`（其中 `T` 为编译期常量类型）的接收者上调用。
