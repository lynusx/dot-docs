---
title: Array
slug: Array-class
---

固定大小的 [T] 数组。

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

用于在 [Struct] 中指定 [Array] 维度的注解。

```dart
final class MyStruct extends Struct {
  @Array(8)
  external Array<Uint8> inlineArray;

  @Array(2, 2, 2)
  external Array<Array<Array<Uint8>>> threeDimensionalInlineArray;
}
```

不要在常规代码中调用。

### multi

```dart
const Array.multi(List<int> dimensions)
```

用于在 [Struct] 中指定 [Array] 维度的注解。

```dart
final class MyStruct extends Struct {
  @Array.multi([2, 2, 2])
  external Array<Array<Array<Uint8>>> threeDimensionalInlineArray;

  @Array.multi([2, 2, 2, 2, 2, 2, 2, 2])
  external Array<Array<Array<Array<Array<Array<Array<Array<Uint8>>>>>>>> eightDimensionalInlineArray;
}
```

不要在常规代码中调用。

### variable

```dart
const Array.variable([
  int dimension2,
  int dimension3,
  int dimension4,
  int dimension5,
])
```

用于在 [Struct] 中指定可变长度 [Array] 的注解。

只能用于结构体的最后一个字段。计算 [sizeOf] 时**不会**将该结构体的最后一个字段纳入考虑。使用 [AllocatorAlloc.call] **不会**为可变长度数组分配任何后备存储，而应改用 [Allocator.allocate] 并手动计算所需的字节数。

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

可变长度始终是数组的最外层维度。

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

在 FFI 调用和回调中，按值传递的结构体若访问其可变长度内联数组，属于未定义行为。在 C 语言中，按值传递的结构体访问可变长度内联数组同样属于未定义行为。

有关 C 语言中可变长度内联数组的更多信息，请参阅：https://gcc.gnu.org/onlinedocs/gcc/Zero-Length.html。

不要在常规代码中调用。

### variableMulti

```dart
const Array.variableMulti(
  List<int> dimensions, {
  @Since('3.7') int variableDimension,
})
```

用于在 [Struct] 中指定可变长度 [Array] 的注解。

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

可变长度始终是数组的最外层维度。

[variableDimension] 是可变长度数组的最外层维度（默认为零（`0`））。当 [variableDimension] 被设置为大于零（`0`）的值时，计算 [sizeOf] 和 [AllocatorAlloc.call] 时会将该结构体的最后一个字段纳入考虑。

不要在常规代码中调用。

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

用于在 [Struct] 中指定带有可配置可变维度（[dimension1]）的可变长度 [Array] 的注解。

只能用于结构体的最后一个字段。当 [dimension1] 被设置为大于零（`0`）的值时，计算 [sizeOf] 和 [AllocatorAlloc.call] 时会将该结构体的最后一个字段纳入考虑。这在处理 Windows API 时尤其有用，因为大多数带有可变长度数组的结构体都将初始维度定义为一（`1`）。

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

可变长度始终是数组的最外层维度。

不要在常规代码中调用。
