---
title: RuneIterator
slug: RuneIterator-class
---

[Iterator] for reading runes (integer Unicode code points) of a Dart string.

## 构造函数

### new

```dart
RuneIterator(String string)
```

Create an iterator positioned at the beginning of the string.

### at

```dart
RuneIterator.at(String string, int index)
```

Create an iterator positioned before the [index]th code unit of the string.

When created, there is no [current] value. A [moveNext] will use the rune starting at [index] the current value, and a [movePrevious] will use the rune ending just before [index] as the current value.

The [index] position must not be in the middle of a surrogate pair.

## 实例属性

### current
no setter
The rune (integer Unicode code point) starting at the current position in the string.

The value is -1 if there is no current code point.

### currentAsString
no setter
A string containing the current rune.

For runes outside the basic multilingual plane, this will be a String of length 2, containing two code units.

Returns an empty string if there is no [current] value.

### currentSize
no setter
The number of code units comprising the current rune.

Returns zero if there is no current rune ([current] is -1).

### rawIndex
no setter
The starting position of the current rune in the string.

Returns -1 if there is no current rune ([current] is -1).

### rawIndex
Resets the iterator to the rune at the specified index of the string.

Setting a negative [rawIndex], or one greater than or equal to `string.length`, is an error. So is setting it in the middle of a surrogate pair.

Setting the position to the end of the string means that there is no current rune.

### string
String being iterated.

## 实例方法

### moveNext

```dart
bool moveNext()
```

Move to the next code point.

Returns `true` and updates [current] if there is a next code point. Returns `false` otherwise, and then there is no current code point.

### movePrevious

```dart
bool movePrevious()
```

Move back to the previous code point.

Returns `true` and updates [current] if there is a previous code point. Returns `false` otherwise, and then there is no current code point.

### reset

```dart
void reset([int rawIndex = 0])
```

Resets the iterator to the given index into the string.

After this the [current] value is unset. You must call [moveNext] make the rune at the position current, or [movePrevious] for the last rune before the position.

The [rawIndex] must be non-negative and no greater than `string.length`. It must also not be the index of the trailing surrogate of a surrogate pair.

