---
title: PointerPointer
slug: PointerPointer-extension
---

针对类型参数为 [Pointer] 的 [Pointer] 特化的扩展。

## 实例属性

### value

无设置器
位于 [address] 处的指针。

[Pointer] 在存储前会被拆箱（unbox，如同通过 `.address`），加载时会被装箱（box，如同通过 `Pointer.fromAddress`）。

在 32 位平台上，[address] 必须按 4 字节对齐；在 64 位平台上，[address] 必须按 8 字节对齐。

## 实例方法

### elementAt

```dart
Pointer<Pointer<T>> elementAt(int index)
```

指针算术运算（会将元素大小纳入考虑）。

## 操作符

### +

```dart
Pointer<Pointer<T>> operator +(int offset)
```

指向此指针之后第 [offset] 个 [Pointer<T>] 的指针。

返回一个指针，其地址为此指针地址加上 `Pointer<T>` 大小的 [offset] 倍，即 `(this + offset).address == this.address + offset * sizeOf<Pointer<T>>()`。

另外，`(this + offset).value` 等价于 `this[offset]`，赋值时同理。

### -

```dart
Pointer<Pointer<T>> operator -(int offset)
```

指向此指针之前第 [offset] 个 [Pointer<T>] 的指针。

等价于 `this + (-offset)`。

返回一个指针，其地址为此指针地址减去 `Pointer<T>` 大小的 [offset] 倍，即 `(this - offset).address == this.address - offset * sizeOf<Pointer<T>>()`。

另外，`(this - offset).value` 等价于 `this[-offset]`，赋值时同理。

### []

```dart
Pointer<T> operator [](int index)
```

从偏移 [index] 处的位置加载一个 Dart 值。

[Pointer] 在存储前会被拆箱（unbox，如同通过 `.address`），加载时会被装箱（box，如同通过 `Pointer.fromAddress`）。

在 32 位平台上，[address] 必须按 4 字节对齐；在 64 位平台上，[address] 必须按 8 字节对齐。

### []=

```dart
void operator []=(int index, Pointer<T> value)
```

将一个 Dart 值存储到偏移 [index] 处的位置。

[Pointer] 在存储前会被拆箱（unbox，如同通过 `.address`），加载时会被装箱（box，如同通过 [Pointer.fromAddress]）。

在 32 位平台上，[address] 必须按 4 字节对齐；在 64 位平台上，[address] 必须按 8 字节对齐。
