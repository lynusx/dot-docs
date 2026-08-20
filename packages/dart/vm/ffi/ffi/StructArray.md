---
title: StructArray
slug: StructArray-extension
---

对 [Struct] 类型的 [Array] 执行边界检查的索引方法。

## 实例属性

### elements

无 setter
此数组字节的列表视图。

其长度和元素（通过索引运算符访问）与该数组相同。

## 操作符

### []

```dart
T operator [](int index)
```

此扩展方法必须在类型为 `Pointer<T>` 的接收者上调用，其中 `T` 是编译期常量类型。
