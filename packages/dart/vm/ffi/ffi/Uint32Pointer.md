---
title: Uint32Pointer
slug: Uint32Pointer-extension
---

Extension on [Pointer] specialized for the type argument [Uint32].

## 实例属性

### value

no setter
The 32-bit unsigned integer at [address].

A Dart integer is truncated to 32 bits (as if by `.toUnsigned(32)`) before being stored, and the 32-bit value is zero-extended when it is loaded.

The [address] must be 4-byte aligned.

## 实例方法

### asTypedList

```dart
Uint32List asTypedList(
  int length, {
  @Since('3.1') Pointer<NativeFinalizerFunction>? finalizer,
  @Since('3.1') Pointer<Void>? token,
})
```

Creates a typed list view backed by memory in the address space.

The returned view will allow access to the memory range from [address] to `address + sizeOf<Uint32>() * length`.

The user has to ensure the memory range is accessible while using the returned list.

If provided, [finalizer] will be run on the pointer once the typed list is GCed. If provided, [token] will be passed to [finalizer], otherwise the this pointer itself will be passed.

The [address] must be 4-byte aligned.

### elementAt

```dart
Pointer<Uint32> elementAt(int index)
```

Pointer arithmetic (takes element size into account).

## 操作符

### +

```dart
Pointer<Uint32> operator +(int offset)
```

A pointer to the [offset]th [Uint32] after this one.

Returns a pointer to the [Uint32] whose address is [offset] times the size of `Uint32` after the address of this pointer. That is `(this + offset).address == this.address + offset * sizeOf<Uint32>()`.

Also `(this + offset).value` is equivalent to `this[offset]`, and similarly for setting.

### -

```dart
Pointer<Uint32> operator -(int offset)
```

A pointer to the [offset]th [Uint32] before this one.

Equivalent to `this + (-offset)`.

Returns a pointer to the [Uint32] whose address is [offset] times the size of `Uint32` before the address of this pointer. That is, `(this - offset).address == this.address - offset * sizeOf<Uint32>()`.

Also, `(this - offset).value` is equivalent to `this[-offset]`, and similarly for setting,

### []

```dart
int operator [](int index)
```

The 32-bit unsigned integer at `address + sizeOf<Uint32>() * index`.

A Dart integer is truncated to 32 bits (as if by `.toUnsigned(32)`) before being stored, and the 32-bit value is zero-extended when it is loaded.

The [address] must be 4-byte aligned.

### []=

```dart
void operator []=(int index, int value)
```

The 32-bit unsigned integer at `address + sizeOf<Uint32>() * index`.

A Dart integer is truncated to 32 bits (as if by `.toUnsigned(32)`) before being stored, and the 32-bit value is zero-extended when it is loaded.

The [address] must be 4-byte aligned.
