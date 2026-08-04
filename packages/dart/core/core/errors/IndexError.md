---
title: IndexError
slug: IndexError-class
---

A specialized [RangeError] used when an index is not in the range `0..indexable.length-1`.

Also contains the indexable object, its length at the time of the error, and the invalid index itself.

## 构造函数

### new

```dart
IndexError(
  int invalidValue,
  dynamic indexable, [
  String? name,
  String? message,
  int? length,
])
```

Creates a new [IndexError] stating that [invalidValue] is not a valid index into [indexable].

The [length] is the length of [indexable] at the time of the error. If `length` is omitted, it defaults to `indexable.length`.

The message is used as part of the string representation of the error.

### withLength

```dart
IndexError.withLength(
  int invalidValue,
  int length, {
  Object? indexable,
  String? name,
  String? message,
})
```

Creates a new [IndexError] stating that [invalidValue] is not a valid index into [indexable].

The [length] is the length of [indexable] at the time of the error.

The message is used as part of the string representation of the error.

## 静态方法

### check

```dart
int check(
  int index,
  int length, {
  Object? indexable,
  String? name,
  String? message,
})
```

Check that [index] is a valid index into an indexable object.

Throws if [index] is not a valid index.

An indexable object is one that has a `length` and an index-operator `[]` that accepts an index if `0 <= index < length`.

The [length] is the length of the indexable object.

The [indexable], if provided, is the indexable object.

The [name] is the parameter name of the index value. Defaults to "index", and can be set to null to omit a name from the error string, if the invalid index was not a parameter.

The [message], if provided, is included in the error string.

Returns [index] if it is a valid index.

## 实例属性

### indexable
The indexable object that [invalidValue] was not a valid index into.

Can be, for example, a [List] or [String], which both have index based operations.

### length
The length of [indexable] at the time of the error.

