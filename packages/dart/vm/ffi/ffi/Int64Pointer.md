---
title: Int64Pointer
slug: Int64Pointer-extension
---

Extension on [Pointer] specialized for the type argument [Int64].

## 实例属性

### value

no setter
The 64-bit two's complement integer at [address].

The [address] must be 8-byte aligned.

## 实例方法

### asTypedList

```dart
Int64List asTypedList(
  int length, {
  @Since('3.1') Pointer<NativeFinalizerFunction>? finalizer,
  @Since('3.1') Pointer<Void>? token,
})
```

Creates a typed list view backed by memory in the address space.

The returned view will allow access to the memory range from [address] to `address + sizeOf<Int64>() * length`.

The user has to ensure the memory range is accessible while using the returned list.

If provided, [finalizer] will be run on the pointer once the typed list is GCed. If provided, [token] will be passed to [finalizer], otherwise the this pointer itself will be passed.

The [address] must be 8-byte aligned.

### elementAt

```dart
Pointer<Int64> elementAt(int index)
```

Pointer arithmetic (takes element size into account).

## 操作符

### +

```dart
Pointer<Int64> operator +(int offset)
```

A pointer to the [offset]th [Int64] after this one.

Returns a pointer to the [Int64] whose address is [offset] times the size of `Int64` after the address of this pointer. That is `(this + offset).address == this.address + offset * sizeOf<Int64>()`.

Also `(this + offset).value` is equivalent to `this[offset]`, and similarly for setting.

### -

```dart
Pointer<Int64> operator -(int offset)
```

A pointer to the [offset]th [Int64] before this one.

Equivalent to `this + (-offset)`.

Returns a pointer to the [Int64] whose address is [offset] times the size of `Int64` before the address of this pointer. That is, `(this - offset).address == this.address - offset * sizeOf<Int64>()`.

Also, `(this - offset).value` is equivalent to `this[-offset]`, and similarly for setting,

### []

```dart
int operator [](int index)
```

The 64-bit two's complement integer at `address + sizeOf<Int64>() * index`.

The [address] must be 8-byte aligned.

### []=

```dart
void operator []=(int index, int value)
```

The 64-bit two's complement integer at `address + sizeOf<Int64>() * index`.

The [address] must be 8-byte aligned.
