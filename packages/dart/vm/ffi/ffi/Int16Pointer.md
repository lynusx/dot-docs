---
title: Int16Pointer
slug: Int16Pointer-extension
---

在 [Pointer] 上针对类型实参 [Int16] 特化的扩展。

## 实例属性

### value

无 setter
位于 [address] 处的 16 位二进制补码整数。

存储前，Dart 整数会被截断为 16 位（如同调用 `.toSigned(16)`）；加载时，该 16 位值会被符号扩展。

[address] 必须按 2 字节对齐。

## 实例方法

### asTypedList

```dart
Int16List asTypedList(
  int length, {
  @Since('3.1') Pointer<NativeFinalizerFunction>? finalizer,
  @Since('3.1') Pointer<Void>? token,
})
```

创建一个由该地址空间内存支持的类型化列表视图。

返回的视图允许访问从 [address] 到 `address + sizeOf<Int16>() * length` 的内存范围。

调用方必须确保在使用返回的列表期间该内存范围可访问。

如果提供了 [finalizer]，它会在该类型化列表被垃圾回收后针对该指针运行。如果提供了 [token]，它会被传递给 [finalizer]；否则会传递该指针本身。

[address] 必须按 2 字节对齐。

### elementAt

```dart
Pointer<Int16> elementAt(int index)
```

指针运算（会考虑元素大小）。

## 操作符

### +

```dart
Pointer<Int16> operator +(int offset)
```

指向此指针之后第 [offset] 个 [Int16] 的指针。

返回一个指针，其地址是此指针地址加上 `offset` 乘以 `Int16` 的大小。即 `(this + offset).address == this.address + offset * sizeOf<Int16>()`。

同样，`(this + offset).value` 等价于 `this[offset]`，赋值同理。

### -

```dart
Pointer<Int16> operator -(int offset)
```

指向此指针之前第 [offset] 个 [Int16] 的指针。

等价于 `this + (-offset)`。

返回一个指针，其地址是此指针地址减去 `offset` 乘以 `Int16` 的大小。即 `(this - offset).address == this.address - offset * sizeOf<Int16>()`。

同样，`(this - offset).value` 等价于 `this[-offset]`，赋值同理。

### []

```dart
int operator [](int index)
```

位于 `address + sizeOf<Int16>() * index` 处的 16 位二进制补码整数。

存储前，Dart 整数会被截断为 16 位（如同调用 `.toSigned(16)`）；加载时，该 16 位值会被符号扩展。

[address] 必须按 2 字节对齐。

### []=

```dart
void operator []=(int index, int value)
```

位于 `address + sizeOf<Int16>() * index` 处的 16 位二进制补码整数。

存储前，Dart 整数会被截断为 16 位（如同调用 `.toSigned(16)`）；加载时，该 16 位值会被符号扩展。

[address] 必须按 2 字节对齐。
