---
title: AbiSpecificIntegerArray
slug: AbiSpecificIntegerArray-extension
---

针对 [AbiSpecificInteger] 类型的 [Array] 提供的带边界检查的索引方法。

## 实例属性

### elements

无 setter
此数组字节的列表视图。

其长度和元素（通过索引运算符访问）与此数组相同，对列表或此数组任一方的写入都会在另一方中可见。

## 操作符

### []

```dart
int operator [](int index)
```

从此数组的 [index] 处加载一个 Dart 值。

调用此扩展方法时，接收者的类型必须是 `Array<T>`，且 `T` 是编译期常量类型。

### []=

```dart
void operator []=(int index, int value)
```

将一个 Dart 值存入此数组的 [index] 处。

调用此扩展方法时，接收者的类型必须是 `Array<T>`，且 `T` 是编译期常量类型。
