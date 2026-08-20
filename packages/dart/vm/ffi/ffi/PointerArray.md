---
title: PointerArray
slug: PointerArray-extension
---

对 [Pointer] 类型的 [Array] 执行边界检查的索引方法。

## 实例属性

### elements

无 setter
此数组字节的列表视图。

其长度和元素（通过索引运算符访问）与该数组相同，对列表或该数组任一方的写入在两者中都可见。

## 操作符

### []

```dart
Pointer<T> operator [](int index)
```

从此数组的 [index] 处加载一个 Dart 值。

此扩展方法必须在类型为 `Array<T>` 的接收者上调用，其中 `T` 是编译期常量类型。

### []=

```dart
void operator []=(int index, Pointer<T> value)
```

将一个 Dart 值存储到此数组的 [index] 处。

此扩展方法必须在类型为 `Array<T>` 的接收者上调用，其中 `T` 是编译期常量类型。
