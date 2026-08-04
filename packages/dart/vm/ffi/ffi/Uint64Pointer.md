---
title: Uint64Pointer
slug: Uint64Pointer-extension
---

Extension on [Pointer] specialized for the type argument [Uint64].

## 实例属性

### value
no setter
The 64-bit unsigned integer at [address].

The [address] must be 8-byte aligned.

## 实例方法

### asTypedList

```dart
Uint64List asTypedList(
  int length, {
  @Since('3.1') Pointer<NativeFinalizerFunction>? finalizer,
  @Since('3.1') Pointer<Void>? token,
})
```

Creates a typed list view backed by memory in the address space.

The returned view will allow access to the memory range from [address] to `address + sizeOf<Uint64>() * length`.

The user has to ensure the memory range is accessible while using the returned list.

If provided, [finalizer] will be run on the pointer once the typed list is GCed. If provided, [token] will be passed to [finalizer], otherwise the this pointer itself will be passed.

The [address] must be 8-byte aligned.

### elementAt

```dart
Pointer<Uint64> elementAt(int index)
```

Pointer arithmetic (takes element size into account).

## 操作符

### +

```dart
Pointer<Uint64> operator +(int offset)
```

A pointer to the [offset]th [Uint64] after this one.

Returns a pointer to the [Uint64] whose address is [offset] times the size of `Uint64` after the address of this pointer. That is `(this + offset).address == this.address + offset * sizeOf<Uint64>()`.

Also `(this + offset).value` is equivalent to `this[offset]`, and similarly for setting.

### -

```dart
Pointer<Uint64> operator -(int offset)
```

A pointer to the [offset]th [Uint64] before this one.

Equivalent to `this + (-offset)`.

Returns a pointer to the [Uint64] whose address is [offset] times the size of `Uint64` before the address of this pointer. That is, `(this - offset).address == this.address - offset * sizeOf<Uint64>()`.

Also, `(this - offset).value` is equivalent to `this[-offset]`, and similarly for setting,

### []

```dart
int operator [](int index)
```

The 64-bit unsigned integer at `address + sizeOf<Uint64>() * index`.

The [address] must be 8-byte aligned.

### []=

```dart
void operator []=(int index, int value)
```

The 64-bit unsigned integer at `address + sizeOf<Uint64>() * index`.

The [address] must be 8-byte aligned.

