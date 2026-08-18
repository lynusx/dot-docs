---
title: Uint64List
slug: Uint64List-class
---

A fixed-length list of 64-bit unsigned integers that is viewable as a [TypedData].

For long lists, this implementation can be considerably more space- and time-efficient than the default [List] implementation.

Integers stored in the list are truncated to their low 64 bits, interpreted as an unsigned 64-bit integer with values in the range 0 to 18446744073709551615.

It is a compile-time error for a class to attempt to extend or implement `Uint64List`.

## 构造函数

### new

```dart
Uint64List(int length)
```

Creates a [Uint64List] of the specified length (in elements), all of whose elements are initially zero.

The list is backed by a [ByteBuffer] containing precisely [length] times 8 bytes.

### fromList

```dart
Uint64List.fromList(List<int> elements)
```

Creates a [Uint64List] with the same length as the [elements] list and copies over the elements.

Values are truncated to fit in the list when they are copied, the same way storing values truncates them.

The list is backed by a [ByteBuffer] containing precisely `elements.length` times 8 bytes.

### sublistView

```dart
Uint64List.sublistView(TypedData data, [int start = 0, int? end])
```

Creates a [Uint64List] view on a range of elements of [data].

Creates a view on the range of `data.buffer` which corresponds to the elements of [data] from [start] until [end]. If [data] is a typed data list, like [Uint16List], then the view is on the bytes of the elements with indices from [start] until [end]. If [data] is a [ByteData], it's treated like a list of bytes.

If provided, [start] and [end] must satisfy

0 &le; `start` &le; `end` &le; _elementCount_

where _elementCount_ is the number of elements in [data], which is the same as the [List.length] of a typed data list.

If omitted, [start] defaults to zero and [end] to _elementCount_.

The start and end indices of the range of bytes being viewed must be multiples of eight.

### view

```dart
Uint64List.view(ByteBuffer buffer, [int offsetInBytes = 0, int? length])
```

Creates an [Uint64List] _view_ of the specified region in the specified byte buffer.

Changes in the [Uint64List] will be visible in the byte buffer and vice versa. If the [offsetInBytes] index of the region is not specified, it defaults to zero (the first byte in the byte buffer). If the length is not provided, the view extends to the end of the byte buffer.

The [offsetInBytes] and [length] must be non-negative, and [offsetInBytes] + ([length] * [bytesPerElement]) must be less than or equal to the length of [buffer].

The [offsetInBytes] must be a multiple of [bytesPerElement].

Note that when creating a view from a [TypedData] list or byte data, that list or byte data may itself be a view on a larger buffer with a [TypedData.offsetInBytes] greater than zero. Merely doing `Uint64List.view(other.buffer, 0, count)` may not point to the bytes you intended. Instead you may need to do:

```dart
Uint64List.view(other.buffer, other.offsetInBytes, count)
```

Alternatively, use [Uint64List.sublistView] which includes this computation:

```dart
Uint64List.sublistView(other, 0, count);
```

(The third argument is an end index rather than a length, so if you start from a position greater than zero, you need not reduce the count correspondingly).

## 实例方法

### asUnmodifiableView

```dart
Uint64List asUnmodifiableView()
```

A read-only view of this [Uint64List].

### sublist

```dart
Uint64List sublist(int start, [int? end])
```

Creates a new list containing the elements between [start] and [end].

The new list is a `Uint64List` containing the elements of this list at positions greater than or equal to [start] and less than [end] in the same order as they occur in this list.

```dart
var numbers = Uint64List.fromList([0, 1, 2, 3, 4]);
print(numbers.sublist(1, 3)); // [1, 2]
print(numbers.sublist(1, 3).runtimeType); // Uint64List
```

If [end] is omitted, it defaults to the [length] of this list.

```dart
print(numbers.sublist(1)); // [1, 2, 3, 4]
```

The `start` and `end` positions must satisfy the relations 0 ≤ `start` ≤ `end` ≤ `this.length`. If `end` is equal to `start`, then the returned list is empty.
