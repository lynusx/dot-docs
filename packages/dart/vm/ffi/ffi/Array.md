---
title: Array
slug: Array-class
---

A fixed-sized array of [T]s.

## 构造函数

### new

```dart
const Array(
  int dimension1, [
  int dimension2,
  int dimension3,
  int dimension4,
  int dimension5,
])
```

Annotation to specify [Array] dimensions in [Struct]s.

```dart
final class MyStruct extends Struct {
  @Array(8)
  external Array<Uint8> inlineArray;

  @Array(2, 2, 2)
  external Array<Array<Array<Uint8>>> threeDimensionalInlineArray;
}
```

Do not invoke in normal code.

### multi

```dart
const Array.multi(List<int> dimensions)
```

Annotation to specify [Array] dimensions in [Struct]s.

```dart
final class MyStruct extends Struct {
  @Array.multi([2, 2, 2])
  external Array<Array<Array<Uint8>>> threeDimensionalInlineArray;

  @Array.multi([2, 2, 2, 2, 2, 2, 2, 2])
  external Array<Array<Array<Array<Array<Array<Array<Array<Uint8>>>>>>>> eightDimensionalInlineArray;
}
```

Do not invoke in normal code.

### variable

```dart
const Array.variable([
  int dimension2,
  int dimension3,
  int dimension4,
  int dimension5,
])
```

Annotation to specify a variable length [Array] in [Struct]s.

Can only be used on the last field of a struct. The last field of the struct is _not_ taken into account in [sizeOf]. Using an [AllocatorAlloc.call] will _not_ allocate any backing storage for the variable length array. Instead use [Allocator.allocate] and calculate the required number of bytes manually.

```dart
import 'dart:ffi';
import 'package:ffi/ffi.dart';

final class MyStruct extends Struct {
  @Size()
  external int length;

  @Array.variable()
  external Array<Uint8> inlineArray;

  static Pointer<MyStruct> allocate(Allocator allocator, int length) {
    final lengthInBytes = sizeOf<MyStruct>() + sizeOf<Uint8>() * length;
    final result = allocator.allocate<MyStruct>(lengthInBytes);
    result.ref.length = length;
    return result;
  }
}

void main() {
  final myStruct = MyStruct.allocate(calloc, 10);
}
```

The variable length is always the outermost dimension of the array.

```dart
import 'dart:ffi';
import 'package:ffi/ffi.dart';

final class MyStruct extends Struct {
  @Size()
  external int length;

  @Array.variable(10, 10)
  external Array<Array<Array<Uint8>>> inlineArray;

  static Pointer<MyStruct> allocate(Allocator allocator, int length) {
    final lengthInBytes = sizeOf<MyStruct>() + sizeOf<Uint8>() * length * 100;
    final result = allocator.allocate<MyStruct>(lengthInBytes);
    result.ref.length = length;
    return result;
  }
}
```

Accessing variable length inline arrays of structs passed by value in FFI calls and callbacks is undefined behavior. Accessing variable length inline arrays in structs passed by value is undefined behavior in C.

For more information about variable length inline arrays in C, please refer to: https://gcc.gnu.org/onlinedocs/gcc/Zero-Length.html.

Do not invoke in normal code.

### variableMulti

```dart
const Array.variableMulti(
  List<int> dimensions, {
  @Since('3.7') int variableDimension,
})
```

Annotation to a variable length [Array] in [Struct]s.

```dart
final class MyStruct extends Struct {
  @Array.variableMulti([2, 2])
  external Array<Array<Array<Uint8>>> threeDimensionalInlineArray;
}

final class MyStruct2 extends Struct {
  @Array.variableMulti(variableDimension: 1, [2, 2, 2])
  external Array<Array<Array<Array<Uint8>>>> fourDimensionalInlineArray;
}

final class MyStruct3 extends Struct {
  @Array.variableMulti([2, 2, 2, 2, 2, 2, 2])
  external Array<Array<Array<Array<Array<Array<Array<Array<Uint8>>>>>>>> eightDimensionalInlineArray;
}
```

The variable length is always the outermost dimension of the array.

[variableDimension] is the outermost dimension of the variable length array (defaults to zero (`0`)). When [variableDimension] is set to a value greater than zero (`0`), the last field of the struct is taken into account in [sizeOf] and [AllocatorAlloc.call].

Do not invoke in normal code.

### variableWithVariableDimension

```dart
const Array.variableWithVariableDimension([
  int dimension1,
  int dimension2,
  int dimension3,
  int dimension4,
  int dimension5,
])
```

Annotation to specify a variable length [Array] with a configurable variable dimension ([dimension1]) in [Struct]s.

Can only be used on the last field of a struct. When [dimension1] is set to a value greater than zero (`0`), the last field of the struct is taken into account in [sizeOf] and [AllocatorAlloc.call]. This is particularly useful when working with Windows APIs, where most structs with variable length arrays are defined to have an initial dimension of one (`1`).

```dart
import 'dart:ffi';
import 'package:ffi/ffi.dart';

final class MyStruct extends Struct {
  @Size()
  external int length;

  @Array.variableWithVariableDimension(1)
  external Array<Uint8> inlineArray;

  static Pointer<MyStruct> allocate(Allocator allocator, int length) {
    final lengthInBytes = sizeOf<MyStruct>() + sizeOf<Uint8>() * (length - 1);
    final result = allocator.allocate<MyStruct>(lengthInBytes);
    result.ref.length = length;
    return result;
  }
}

void main() {
  final myStruct = MyStruct.allocate(calloc, 10);
}
```

The variable length is always the outermost dimension of the array.

Do not invoke in normal code.

