---
title: Uint8Pointer
slug: Uint8Pointer-extension
---

Extension on [Pointer] specialized for the type argument [Uint8].

## 实例属性

### value

no setter
The 8-bit unsigned integer at [address].

A Dart integer is truncated to 8 bits (as if by `.toUnsigned(8)`) before being stored, and the 8-bit value is zero-extended when it is loaded.

## 实例方法

### asTypedList

```dart
Uint8List asTypedList(
  int length, {
  @Since('3.1') Pointer<NativeFinalizerFunction>? finalizer,
  @Since('3.1') Pointer<Void>? token,
})
```

Creates a typed list view backed by memory in the address space.

The returned view will allow access to the memory range from [address] to `address + sizeOf<Uint8>() * length`.

The user has to ensure the memory range is accessible while using the returned list.

If provided, [finalizer] will be run on the pointer once the typed list is GCed. If provided, [token] will be passed to [finalizer], otherwise the this pointer itself will be passed.

### elementAt

```dart
Pointer<Uint8> elementAt(int index)
```

Pointer arithmetic (takes element size into account).

## 操作符

### +

```dart
Pointer<Uint8> operator +(int offset)
```

A pointer to the [offset]th [Uint8] after this one.

Returns a pointer to the [Uint8] whose address is [offset] times the size of `Uint8` after the address of this pointer. That is `(this + offset).address == this.address + offset * sizeOf<Uint8>()`.

Also `(this + offset).value` is equivalent to `this[offset]`, and similarly for setting.

### -

```dart
Pointer<Uint8> operator -(int offset)
```

A pointer to the [offset]th [Uint8] before this one.

Equivalent to `this + (-offset)`.

Returns a pointer to the [Uint8] whose address is [offset] times the size of `Uint8` before the address of this pointer. That is, `(this - offset).address == this.address - offset * sizeOf<Uint8>()`.

Also, `(this - offset).value` is equivalent to `this[-offset]`, and similarly for setting,

### []

```dart
int operator [](int index)
```

The 8-bit unsigned integer at `address + sizeOf<Uint8>() * index`.

A Dart integer is truncated to 8 bits (as if by `.toUnsigned(8)`) before being stored, and the 8-bit value is zero-extended when it is loaded.

### []=

```dart
void operator []=(int index, int value)
```

The 8-bit unsigned integer at `address + sizeOf<Uint8>() * index`.

A Dart integer is truncated to 8 bits (as if by `.toUnsigned(8)`) before being stored, and the 8-bit value is zero-extended when it is loaded.
