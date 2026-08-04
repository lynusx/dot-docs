---
title: AbiSpecificIntegerPointer
slug: AbiSpecificIntegerPointer-extension
---

Extension on [Pointer] specialized for the type argument [AbiSpecificInteger].

## 实例属性

### value
no setter
The integer at [address].

## 实例方法

### elementAt

```dart
Pointer<T> elementAt(int index)
```

Pointer arithmetic (takes element size into account).

## 操作符

### +

```dart
Pointer<T> operator +(int offset)
```

A pointer to the [offset]th [T] after this one.

Returns a pointer to the [T] whose address is [offset] times the size of `T` after the address of this pointer. That is `(this + offset).address == this.address + offset * sizeOf<T>()`.

Also `(this + offset).value` is equivalent to `this[offset]`, and similarly for setting.

### -

```dart
Pointer<T> operator -(int offset)
```

A pointer to the [offset]th [T] before this one.

Equivalent to `this + (-offset)`.

Returns a pointer to the [T] whose address is [offset] times the size of `T` before the address of this pointer. That is, `(this - offset).address == this.address - offset * sizeOf<T>()`.

Also, `(this - offset).value` is equivalent to `this[-offset]`, and similarly for setting,

### []

```dart
int operator [](int index)
```

The integer at `address + sizeOf<T>() * index`.

### []=

```dart
void operator []=(int index, int value)
```

The integer at `address + sizeOf<T>() * index`.

