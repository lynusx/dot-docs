---
title: AbiSpecificIntegerPointer
slug: AbiSpecificIntegerPointer-extension
---

针对类型参数 [AbiSpecificInteger] 特化的 [Pointer] 扩展。

## 实例属性

### value

无 setter
[address] 处的整数。

## 实例方法

### elementAt

```dart
Pointer<T> elementAt(int index)
```

指针运算（会考虑元素大小）。

## 操作符

### +

```dart
Pointer<T> operator +(int offset)
```

指向此指针之后第 [offset] 个 [T] 的指针。

返回一个指针，其地址是此指针的地址加上 `offset` 乘以 `T` 的大小，即 `(this + offset).address == this.address + offset * sizeOf<T>()`。

同时，`(this + offset).value` 等价于 `this[offset]`，赋值时也是如此。

### -

```dart
Pointer<T> operator -(int offset)
```

指向此指针之前第 [offset] 个 [T] 的指针。

等价于 `this + (-offset)`。

返回一个指针，其地址是此指针的地址减去 `offset` 乘以 `T` 的大小，即 `(this - offset).address == this.address - offset * sizeOf<T>()`。

同时，`(this - offset).value` 等价于 `this[-offset]`，赋值时也是如此。

### []

```dart
int operator [](int index)
```

位于 `address + sizeOf<T>() * index` 处的整数。

### []=

```dart
void operator []=(int index, int value)
```

位于 `address + sizeOf<T>() * index` 处的整数。
