---
title: DoublePointer
slug: DoublePointer-extension
---

Extension on [Pointer] specialized for the type argument [Double].

## 实例属性

### value
no setter
The double at [address].

The [address] must be 8-byte aligned.

## 实例方法

### asTypedList

```dart
Float64List asTypedList(
  int length, {
  @Since('3.1') Pointer<NativeFinalizerFunction>? finalizer,
  @Since('3.1') Pointer<Void>? token,
})
```

Creates a typed list view backed by memory in the address space.

The returned view will allow access to the memory range from [address] to `address + sizeOf<Double>() * length`.

The user has to ensure the memory range is accessible while using the returned list.

If provided, [finalizer] will be run on the pointer once the typed list is GCed. If provided, [token] will be passed to [finalizer], otherwise the this pointer itself will be passed.

The [address] must be 8-byte aligned.

### elementAt

```dart
Pointer<Double> elementAt(int index)
```

Pointer arithmetic (takes element size into account).

## 操作符

### +

```dart
Pointer<Double> operator +(int offset)
```

A pointer to the [offset]th [Double] after this one.

Returns a pointer to the [Double] whose address is [offset] times the size of `Double` after the address of this pointer. That is `(this + offset).address == this.address + offset * sizeOf<Double>()`.

Also `(this + offset).value` is equivalent to `this[offset]`, and similarly for setting.

### -

```dart
Pointer<Double> operator -(int offset)
```

A pointer to the [offset]th [Double] before this one.

Equivalent to `this + (-offset)`.

Returns a pointer to the [Double] whose address is [offset] times the size of `Double` before the address of this pointer. That is, `(this - offset).address == this.address - offset * sizeOf<Double>()`.

Also, `(this - offset).value` is equivalent to `this[-offset]`, and similarly for setting,

### []

```dart
double operator [](int index)
```

The double at `address + sizeOf<Double>() * index`.

The [address] must be 8-byte aligned.

### []=

```dart
void operator []=(int index, double value)
```

The double at `address + sizeOf<Double>() * index`.

The [address] must be 8-byte aligned.

