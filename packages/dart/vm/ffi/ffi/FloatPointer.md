---
title: FloatPointer
slug: FloatPointer-extension
---

Extension on [Pointer] specialized for the type argument [Float].

## 实例属性

### value

no setter
The float at [address].

A Dart double loses precision before being stored, and the float value is converted to a double when it is loaded.

The [address] must be 4-byte aligned.

## 实例方法

### asTypedList

```dart
Float32List asTypedList(
  int length, {
  @Since('3.1') Pointer<NativeFinalizerFunction>? finalizer,
  @Since('3.1') Pointer<Void>? token,
})
```

Creates a typed list view backed by memory in the address space.

The returned view will allow access to the memory range from [address] to `address + sizeOf<Float>() * length`.

The user has to ensure the memory range is accessible while using the returned list.

If provided, [finalizer] will be run on the pointer once the typed list is GCed. If provided, [token] will be passed to [finalizer], otherwise the this pointer itself will be passed.

The [address] must be 4-byte aligned.

### elementAt

```dart
Pointer<Float> elementAt(int index)
```

Pointer arithmetic (takes element size into account).

## 操作符

### +

```dart
Pointer<Float> operator +(int offset)
```

A pointer to the [offset]th [Float] after this one.

Returns a pointer to the [Float] whose address is [offset] times the size of `Float` after the address of this pointer. That is `(this + offset).address == this.address + offset * sizeOf<Float>()`.

Also `(this + offset).value` is equivalent to `this[offset]`, and similarly for setting.

### -

```dart
Pointer<Float> operator -(int offset)
```

A pointer to the [offset]th [Float] before this one.

Equivalent to `this + (-offset)`.

Returns a pointer to the [Float] whose address is [offset] times the size of `Float` before the address of this pointer. That is, `(this - offset).address == this.address - offset * sizeOf<Float>()`.

Also, `(this - offset).value` is equivalent to `this[-offset]`, and similarly for setting,

### []

```dart
double operator [](int index)
```

The float at `address + sizeOf<Float>() * index`.

A Dart double loses precision before being stored, and the float value is converted to a double when it is loaded.

The [address] must be 4-byte aligned.

### []=

```dart
void operator []=(int index, double value)
```

The float at `address + sizeOf<Float>() * index`.

A Dart double loses precision before being stored, and the float value is converted to a double when it is loaded.

The [address] must be 4-byte aligned.
