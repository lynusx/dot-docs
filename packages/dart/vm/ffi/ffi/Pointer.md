---
title: Pointer
slug: Pointer-class
---

Represents a pointer into the native C memory. Cannot be extended.

## 构造函数

### fromAddress

```dart
Pointer.fromAddress(int ptr)
```

Construction from raw integer.

## 静态方法

### fromFunction

```dart
Pointer<NativeFunction<T>> fromFunction(
  @DartRepresentationOf('T') Function f, [
  Object? exceptionalReturn,
])
```

Convert Dart function to a C function pointer, automatically marshalling the arguments and return value

If an exception is thrown while calling `f()`, the native function will return `exceptionalReturn`, which must be assignable to return type of `f`.

The returned function address can only be invoked on the mutator (main) thread of the current isolate. It will abort the process if invoked on any other thread. Use [NativeCallable.listener] to create callbacks that can be invoked from any thread.

The pointer returned will remain alive for the duration of the current isolate's lifetime. After the isolate it was created in is terminated, invoking it from native code will cause undefined behavior.

[Pointer.fromFunction] only accepts static or top level functions. Use [NativeCallable.isolateLocal] to create callbacks from any Dart function or closure.

## 实例属性

### address

no setter
Access to the raw pointer value. On 32-bit systems, the upper 32-bits of the result are 0.

### hashCode

no setter
The hash code for a Pointer only depends on its address.

## 实例方法

### cast

```dart
Pointer<U> cast()
```

Reinterprets the address of this pointer as the address of a [U].

This function is completely unchecked, no attempts are made to validate that the bytes at the address are actually a valid native value of type [U].

## 操作符

### ==

```dart
bool operator ==(Object other)
```

Equality for Pointers only depends on their address.
