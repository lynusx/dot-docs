---
title: StructPointer
slug: StructPointer-extension
---

针对类型参数为 [Struct] 的 [Pointer] 特化的扩展。

## 实例属性

### ref

无设置器
此指针所引用结构体的 Dart 视图。

读取 [ref] 会创建一个引用，用于访问此结构体的字段，其数据由 [address] 处的原生内存支撑。[address] 必须按照平台的结构体对齐规则对齐。

对 [ref] 赋值会将结构体的内容复制到从 [address] 开始的原生内存中。

此扩展方法必须在类型为 `Pointer<T>` 的接收者上调用，其中 `T` 是编译期常量类型。

## 实例方法

### elementAt

```dart
Pointer<T> elementAt(int index)
```

指针算术运算（会将元素大小纳入考虑）。

### refWithFinalizer

```dart
T refWithFinalizer(
  Pointer<NativeFinalizerFunction> finalizer, {
  Pointer<Void>? token,
})
```

此指针所引用结构体的 Dart 视图。

创建一个引用，用于访问此结构体的字段，其数据由 [address] 处的原生内存支撑。[address] 必须按照平台的结构体对齐规则对齐。

将 [finalizer] 附加到该结构体的后备存储上。如果提供了 [token]，则会将其传给 [finalizer]；否则会传入指针（`this`）本身。如果不能保证该结构体一直保持存活，则**不得**再使用该指针（`this`）。建议在调用 [refWithFinalizer] **之前**用该指针完成所有原生调用。

此扩展方法必须在类型为 `Pointer<T>` 的接收者上调用，其中 `T` 是编译期常量类型。

## 操作符

### +

```dart
Pointer<T> operator +(int offset)
```

指向此指针之后第 [offset] 个 [T] 的指针。

返回一个指针，其地址为此指针地址加上 `T` 大小的 [offset] 倍，即 `(this + offset).address == this.address + offset * sizeOf<T>()`。

另外，`(this + offset).value` 等价于 `this[offset]`，赋值时同理。

### -

```dart
Pointer<T> operator -(int offset)
```

指向此指针之前第 [offset] 个 [T] 的指针。

等价于 `this + (-offset)`。

返回一个指针，其地址为此指针地址减去 `T` 大小的 [offset] 倍，即 `(this - offset).address == this.address - offset * sizeOf<T>()`。

另外，`(this - offset).value` 等价于 `this[-offset]`，赋值时同理。

### []

```dart
T operator [](int index)
```

创建一个引用，用于访问此结构体的字段，其数据由地址 `address + sizeOf<T>() * index` 处的原生内存支撑。

[address] 必须按照平台的结构体对齐规则对齐。

此扩展方法必须在类型为 `Pointer<T>` 的接收者上调用，其中 `T` 是编译期常量类型。

### []=

```dart
void operator []=(int index, T value)
```

将 [value] 结构体复制到原生内存中，起始位置为 `address * sizeOf<T>() * index`。

此扩展方法必须在类型为 `Pointer<T>` 的接收者上调用，其中 `T` 是编译期常量类型。
