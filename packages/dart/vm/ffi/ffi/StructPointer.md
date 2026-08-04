---
title: StructPointer
slug: StructPointer-extension
---

Extension on [Pointer] specialized for the type argument [Struct].

## 实例属性

### ref
no setter
A Dart view of the struct referenced by this pointer.

Reading [ref] creates a reference accessing the fields of this struct backed by native memory at [address]. The [address] must be aligned according to the struct alignment rules of the platform.

Assigning to [ref] copies contents of the struct into the native memory starting at [address].

This extension method must be invoked on a receiver of type `Pointer<T>` where `T` is a compile-time constant type.

## 实例方法

### elementAt

```dart
Pointer<T> elementAt(int index)
```

Pointer arithmetic (takes element size into account)

### refWithFinalizer

```dart
T refWithFinalizer(
  Pointer<NativeFinalizerFunction> finalizer, {
  Pointer<Void>? token,
})
```

A Dart view of the struct referenced by this pointer.

Creates a reference accessing the fields of this struct backed by native memory at [address]. The [address] must be aligned according to the struct alignment rules of the platform.

Attaches [finalizer] to the backing store of the struct. If provided, [token] will be passed to [finalizer], otherwise the pointer (`this`) itself will be passed. The pointer (`this`) must _not_ be used anymore if the struct is _not_ guaranteed to be kept alive. Prefer doing any native calls with the pointer _before_ calling [refWithFinalizer].

This extension method must be invoked on a receiver of type `Pointer<T>` where `T` is a compile-time constant type.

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
T operator [](int index)
```

Creates a reference to access the fields of this struct backed by native memory at `address + sizeOf<T>() * index`.

The [address] must be aligned according to the struct alignment rules of the platform.

This extension method must be invoked on a receiver of type `Pointer<T>` where `T` is a compile-time constant type.

### []=

```dart
void operator []=(int index, T value)
```

Copies the [value] struct into native memory, starting at `address * sizeOf<T>() * index`.

This extension method must be invoked on a receiver of type `Pointer<T>` where `T` is a compile-time constant type.

