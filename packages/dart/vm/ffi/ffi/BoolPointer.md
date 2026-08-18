---
title: BoolPointer
slug: BoolPointer-extension
---

Extension on [Pointer] specialized for the type argument [Bool].

## 实例属性

### value

no setter
The bool at [address].

## 实例方法

### elementAt

```dart
Pointer<Bool> elementAt(int index)
```

Pointer arithmetic (takes element size into account).

## 操作符

### +

```dart
Pointer<Bool> operator +(int offset)
```

A pointer to the [offset]th [Bool] after this one.

Returns a pointer to the [Bool] whose address is [offset] times the size of `Bool` after the address of this pointer. That is `(this + offset).address == this.address + offset * sizeOf<Bool>()`.

Also `(this + offset).value` is equivalent to `this[offset]`, and similarly for setting.

### -

```dart
Pointer<Bool> operator -(int offset)
```

A pointer to the [offset]th [Bool] before this one.

Equivalent to `this + (-offset)`.

Returns a pointer to the [Bool] whose address is [offset] times the size of `Bool` before the address of this pointer. That is, `(this - offset).address == this.address - offset * sizeOf<Bool>()`.

Also, `(this - offset).value` is equivalent to `this[-offset]`, and similarly for setting,

### []

```dart
bool operator [](int index)
```

The bool at `address + sizeOf<Bool>() * index`.

### []=

```dart
void operator []=(int index, bool value)
```

The bool at `address + sizeOf<Bool>() * index`.
