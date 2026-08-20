---
title: Uint8Pointer
slug: Uint8Pointer-extension
---

[Pointer] 上针对类型实参 [Uint8] 的扩展。

## 实例属性

### value

无设置器（no setter）
位于 [address] 处的 8 位无符号整数。

存储前，Dart 整数会被截断为 8 位（如同调用 `.toUnsigned(8)`）；加载时该 8 位值会做零扩展。

## 实例方法

### asTypedList

```dart
Uint8List asTypedList(
  int length, {
  @Since('3.1') Pointer<NativeFinalizerFunction>? finalizer,
  @Since('3.1') Pointer<Void>? token,
})
```

创建一个由该地址空间中的内存支持的类型化列表视图。

返回的视图允许访问从 [address] 到 `address + sizeOf<Uint8>() * length` 的内存范围。

使用返回的列表期间，调用者必须确保该内存范围可访问。

如果提供了 [finalizer]，会在该类型化列表被垃圾回收后对指针运行它。如果提供了 [token]，会将其传递给 [finalizer]；否则会传递此指针自身。

### elementAt

```dart
Pointer<Uint8> elementAt(int index)
```

指针运算（会将元素大小纳入考虑）。

## 操作符

### +

```dart
Pointer<Uint8> operator +(int offset)
```

指向此指针之后第 [offset] 个 [Uint8] 的指针。

返回一个指针，其地址是此指针地址之后偏移 `Uint8` 大小的 [offset] 倍。即 `(this + offset).address == this.address + offset * sizeOf<Uint8>()`。

同样，`(this + offset).value` 等价于 `this[offset]`，赋值操作同理。

### -

```dart
Pointer<Uint8> operator -(int offset)
```

指向此指针之前第 [offset] 个 [Uint8] 的指针。

等价于 `this + (-offset)`。

返回一个指针，其地址是此指针地址之前偏移 `Uint8` 大小的 [offset] 倍。即 `(this - offset).address == this.address - offset * sizeOf<Uint8>()`。

同样，`(this - offset).value` 等价于 `this[-offset]`，赋值操作同理。

### []

```dart
int operator [](int index)
```

位于 `address + sizeOf<Uint8>() * index` 处的 8 位无符号整数。

存储前，Dart 整数会被截断为 8 位（如同调用 `.toUnsigned(8)`）；加载时该 8 位值会做零扩展。

### []=

```dart
void operator []=(int index, int value)
```

位于 `address + sizeOf<Uint8>() * index` 处的 8 位无符号整数。

存储前，Dart 整数会被截断为 8 位（如同调用 `.toUnsigned(8)`）；加载时该 8 位值会做零扩展。
