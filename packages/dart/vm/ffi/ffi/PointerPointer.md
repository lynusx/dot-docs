---
title: PointerPointer
slug: PointerPointer-extension
---

Extension on [Pointer] specialized for the type argument [Pointer].

## 实例属性

### value
no setter
The pointer at [address].

A [Pointer] is unboxed before being stored (as if by `.address`), and the pointer is boxed (as if by `Pointer.fromAddress`) when loaded.

On 32-bit platforms the [address] must be 4-byte aligned, and on 64-bit platforms the [address] must be 8-byte aligned.

## 实例方法

### elementAt

```dart
Pointer<Pointer<T>> elementAt(int index)
```

Pointer arithmetic (takes element size into account).

## 操作符

### +

```dart
Pointer<Pointer<T>> operator +(int offset)
```

A pointer to the [offset]th [Pointer<T>] after this one.

Returns a pointer to the [Pointer<T>] whose address is [offset] times the size of `Pointer<T>` after the address of this pointer. That is `(this + offset).address == this.address + offset * sizeOf<Pointer<T>>()`.

Also `(this + offset).value` is equivalent to `this[offset]`, and similarly for setting.

### -

```dart
Pointer<Pointer<T>> operator -(int offset)
```

A pointer to the [offset]th [Pointer<T>] before this one.

Equivalent to `this + (-offset)`.

Returns a pointer to the [Pointer<T>] whose address is [offset] times the size of `Pointer<T>` before the address of this pointer. That is, `(this - offset).address == this.address - offset * sizeOf<Pointer<T>>()`.

Also, `(this - offset).value` is equivalent to `this[-offset]`, and similarly for setting,

### []

```dart
Pointer<T> operator [](int index)
```

Load a Dart value from this location offset by [index].

A [Pointer] is unboxed before being stored (as if by `.address`), and the pointer is boxed (as if by `Pointer.fromAddress`) when loaded.

On 32-bit platforms the [address] must be 4-byte aligned, and on 64-bit platforms the [address] must be 8-byte aligned.

### []=

```dart
void operator []=(int index, Pointer<T> value)
```

Store a Dart value into this location offset by [index].

A [Pointer] is unboxed before being stored (as if by `.address`), and the pointer is boxed (as if by [Pointer.fromAddress]) when loaded.

On 32-bit platforms the [address] must be 4-byte aligned, and on 64-bit platforms the [address] must be 8-byte aligned.

