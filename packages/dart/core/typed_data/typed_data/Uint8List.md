---
title: Uint8List
slug: Uint8List-class
---

A fixed-length list of 8-bit unsigned integers.

For long lists, this implementation can be considerably more space- and time-efficient than the default [List] implementation.

Integers stored in the list are truncated to their low eight bits, interpreted as an unsigned 8-bit integer with values in the range 0 to 255.

It is a compile-time error for a class to attempt to extend or implement `Uint8List`.

## 构造函数

### new

```dart
Uint8List(int length)
```

Creates a [Uint8List] of the specified length (in elements), all of whose elements are initially zero.

The list is backed by a [ByteBuffer] containing precisely [length] bytes.

### fromList

```dart
Uint8List.fromList(List<int> elements)
```

Creates a [Uint8List] with the same length as the [elements] list and copies over the elements.

Values are truncated to fit in the list when they are copied, the same way storing values truncates them.

The list is backed by a [ByteBuffer] containing precisely `elements.length` bytes.

### sublistView

```dart
Uint8List.sublistView(TypedData data, [int start = 0, int? end])
```

Creates a [Uint8List] view on a range of elements of [data].

Creates a view on the range of `data.buffer` which corresponds to the elements of [data] from [start] until [end]. If [data] is a typed data list, like [Uint16List], then the view is on the bytes of the elements with indices from [start] until [end]. If [data] is a [ByteData], it's treated like a list of bytes.

If provided, [start] and [end] must satisfy

0 &le; `start` &le; `end` &le; _elementCount_

where _elementCount_ is the number of elements in [data], which is the same as the [List.length] of a typed data list.

If omitted, [start] defaults to zero and [end] to _elementCount_.

### view

```dart
Uint8List.view(ByteBuffer buffer, [int offsetInBytes = 0, int? length])
```

Creates a [Uint8List] _view_ of the specified region in [buffer].

Changes in the [Uint8List] will be visible in the byte buffer and vice versa. If the [offsetInBytes] index of the region is not specified, it defaults to zero (the first byte in the byte buffer). If the length is not provided, the view extends to the end of the byte buffer.

The [offsetInBytes] and [length] must be non-negative, and [offsetInBytes] + ([length] * [bytesPerElement]) must be less than or equal to the length of [buffer].

Note that when creating a view from a [TypedData] list or byte data, that list or byte data may itself be a view on a larger buffer with a [TypedData.offsetInBytes] greater than zero. Merely doing `Uint8List.view(other.buffer, 0, count)` may not point to the bytes you intended. Instead you may need to do:

```dart
Uint8List.view(other.buffer, other.offsetInBytes, count)
```

Alternatively, use [Uint8List.sublistView] which includes this computation:

```dart
Uint8List.sublistView(other, 0, count);
```

(The third argument is an end index rather than a length, so if you start from a position greater than zero, you need not reduce the count correspondingly).

## 实例方法

### asUnmodifiableView

```dart
Uint8List asUnmodifiableView()
```

A read-only view of this [Uint8List].

### sublist

```dart
Uint8List sublist(int start, [int? end])
```

Creates a new list containing the elements between [start] and [end].

The new list is a `Uint8List` containing the elements of this list at positions greater than or equal to [start] and less than [end] in the same order as they occur in this list.

```dart
var numbers = Uint8List.fromList([0, 1, 2, 3, 4]);
print(numbers.sublist(1, 3)); // [1, 2]
print(numbers.sublist(1, 3).runtimeType); // Uint8List
```

If [end] is omitted, it defaults to the [length] of this list.

```dart
print(numbers.sublist(1)); // [1, 2, 3, 4]
```

The `start` and `end` positions must satisfy the relations 0 ≤ `start` ≤ `end` ≤ `this.length`. If `end` is equal to `start`, then the returned list is empty.

## 操作符

### +

```dart
List<int> operator +(List<int> other)
```

Returns a concatenation of this list and [other].

If [other] is also a typed-data list, then the return list will be a typed data list capable of holding both unsigned 8-bit integers and the elements of [other], otherwise it'll be a normal list of integers.
