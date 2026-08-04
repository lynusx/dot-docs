---
title: RangeError
slug: RangeError-class
---

Error thrown due to an argument value being outside an accepted range.

## 构造函数

### new

```dart
RangeError(message)
```

Create a new [RangeError] with the given [message].

### index

```dart
RangeError.index(
  int index,
  dynamic indexable, [
  String? name,
  String? message,
  int? length,
])
```

Creates a new [RangeError] stating that [index] is not a valid index into [indexable].

An optional [name] can specify the argument name that has the invalid value, and the [message] can override the default error description.

The [length] is the length of [indexable] at the time of the error. If `length` is omitted, it defaults to `indexable.length`.

### range

```dart
RangeError.range(
  num invalidValue,
  int? minValue,
  int? maxValue, [
  String? name,
  String? message,
])
```

Create a new [RangeError] for a value being outside the valid range.

The allowed range is from [minValue] to [maxValue], inclusive. If `minValue` or `maxValue` are `null`, the range is infinite in that direction.

For a range from 0 to the length of something, end exclusive, use [RangeError.index].

An optional [name] can specify the argument name that has the invalid value, and the [message] can override the default error description.

### value

```dart
RangeError.value(num value, [String? name, String? message])
```

Create a new [RangeError] with a message for the given [value].

An optional [name] can specify the argument name that has the invalid value, and the [message] can override the default error description.

## 静态方法

### checkNotNegative

```dart
int checkNotNegative(int value, [String? name, String? message])
```

Check that an integer value is non-negative.

Throws if the value is negative.

If [name] or [message] are provided, they are used as the parameter name and message text of the thrown error. If [name] is omitted, it defaults to `index`.

Returns [value] if it is not negative.

### checkValidIndex

```dart
int checkValidIndex(
  int index,
  dynamic indexable, [
  String? name,
  int? length,
  String? message,
])
```

Check that [index] is a valid index into an indexable object.

Throws if [index] is not a valid index into [indexable].

An indexable object is one that has a `length` and an index-operator `[]` that accepts an index if `0 <= index < length`.

If [name] or [message] are provided, they are used as the parameter name and message text of the thrown error. If [name] is omitted, it defaults to `"index"`.

If [length] is provided, it is used as the length of the indexable object, otherwise the length is found as `indexable.length`.

Returns [index] if it is a valid index.

### checkValidRange

```dart
int checkValidRange(
  int start,
  int? end,
  int length, [
  String? startName,
  String? endName,
  String? message,
])
```

Check that a range represents a slice of an indexable object.

Throws if the range is not valid for an indexable object with the given [length]. A range is valid for an indexable object with a given [length]

if `0 <= [start] <= [end] <= [length]`. An `end` of `null` is considered equivalent to `length`.

The [startName] and [endName] defaults to `"start"` and `"end"`, respectively.

Returns the actual `end` value, which is `length` if `end` is `null`, and `end` otherwise.

### checkValueInInterval

```dart
int checkValueInInterval(
  int value,
  int minValue,
  int maxValue, [
  String? name,
  String? message,
])
```

Check that an integer [value] lies in a specific interval.

Throws if [value] is not in the interval. The interval is from [minValue] to [maxValue], both inclusive.

If [name] or [message] are provided, they are used as the parameter name and message text of the thrown error.

Returns [value] if it is in the interval.

## 实例属性

### end
The maximum value that [value] is allowed to assume.

### start
The minimum value that [value] is allowed to assume.

