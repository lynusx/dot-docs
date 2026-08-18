---
title: Float32List
slug: Float32List-class
---

A fixed-length list of IEEE 754 single-precision binary floating-point numbers that is viewable as a [TypedData].

For long lists, this implementation can be considerably more space- and time-efficient than the default [List] implementation.

Double values stored in the list are converted to the nearest single-precision value. Values read are converted to a double value with the same value.

It is a compile-time error for a class to attempt to extend or implement `Float32List`.

## 构造函数

### new

```dart
Float32List(int length)
```

Creates a [Float32List] of the specified length (in elements), all of whose elements are initially zero.

The list is backed by a [ByteBuffer] containing precisely [length] times 4 bytes.

### fromList

```dart
Float32List.fromList(List<double> elements)
```

Creates a [Float32List] with the same length as the [elements] list and copies over the elements.

Values are truncated to fit in the list when they are copied, the same way storing values truncates them.

The list is backed by a [ByteBuffer] containing precisely `elements.length` times 4 bytes.

### sublistView

```dart
Float32List.sublistView(TypedData data, [int start = 0, int? end])
```

Creates an [Float32List] view on a range of elements of [data].

Creates a view on the range of `data.buffer` which corresponds to the elements of [data] from [start] until [end]. If [data] is a typed data list, like [Uint16List], then the view is on the bytes of the elements with indices from [start] until [end]. If [data] is a [ByteData], it's treated like a list of bytes.

If provided, [start] and [end] must satisfy

0 &le; `start` &le; `end` &le; _elementCount_

where _elementCount_ is the number of elements in [data], which is the same as the [List.length] of a typed data list.

If omitted, [start] defaults to zero and [end] to _elementCount_.

The start and end indices of the range of bytes being viewed must be multiples of four.

### view

```dart
Float32List.view(ByteBuffer buffer, [int offsetInBytes = 0, int? length])
```

Creates a [Float32List] _view_ of the specified region in [buffer].

Changes in the [Float32List] will be visible in the byte buffer and vice versa. If the [offsetInBytes] index of the region is not specified, it defaults to zero (the first byte in the byte buffer). If the length is not provided, the view extends to the end of the byte buffer.

The [offsetInBytes] and [length] must be non-negative, and [offsetInBytes] + ([length] * [bytesPerElement]) must be less than or equal to the length of [buffer].

The [offsetInBytes] must be a multiple of [bytesPerElement].

Note that when creating a view from a [TypedData] list or byte data, that list or byte data may itself be a view on a larger buffer with a [TypedData.offsetInBytes] greater than zero. Merely doing `Float32List.view(other.buffer, 0, count)` may not point to the bytes you intended. Instead you may need to do:

```dart
Float32List.view(other.buffer, other.offsetInBytes, count)
```

Alternatively, use [Float32List.sublistView] which includes this computation:

```dart
Float32List.sublistView(other, 0, count);
```

(The third argument is an end index rather than a length, so if you start from a position greater than zero, you need not reduce the count correspondingly).

## 实例方法

### asUnmodifiableView

```dart
Float32List asUnmodifiableView()
```

A read-only view of this [Float32List].

### sublist

```dart
Float32List sublist(int start, [int? end])
```

Creates a new list containing the elements between [start] and [end].

The new list is a `Float32List` containing the elements of this list at positions greater than or equal to [start] and less than [end] in the same order as they occur in this list.

```dart
var numbers = Float32List.fromList([0.0, 1.0, 2.0, 3.0, 4.0]);
print(numbers.sublist(1, 3)); // [1.0, 2.0]
print(numbers.sublist(1, 3).runtimeType); // Float32List
```

If [end] is omitted, it defaults to the [length] of this list.

```dart
print(numbers.sublist(1)); // [1.0, 2.0, 3.0, 4.0]
```

The `start` and `end` positions must satisfy the relations 0 ≤ `start` ≤ `end` ≤ `this.length`. If `end` is equal to `start`, then the returned list is empty.
