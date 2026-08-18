---
title: IndexError
slug: IndexError-class
---

一种专用的 [RangeError]，用于索引不在 `0..indexable.length-1` 范围内的情况。

同时包含可索引对象本身、错误发生时该对象的长度，以及无效索引值。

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

创建一个新的 [IndexError]，说明 [invalidValue] 不是 [indexable] 的有效索引。

[length] 是错误发生时 [indexable] 的长度。如果省略 `length`，默认为 `indexable.length`。

该消息会作为错误字符串表示的一部分。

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

创建一个新的 [IndexError]，说明 [invalidValue] 不是 [indexable] 的有效索引。

[length] 是错误发生时 [indexable] 的长度。

该消息会作为错误字符串表示的一部分。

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

检查 [index] 是否为某个可索引对象的有效索引。

如果 [index] 不是有效索引则抛出异常。

可索引对象是指拥有 `length` 属性，且其索引运算符 `[]` 在 `0 <= index < length` 时可接受该索引的对象。

[length] 是该可索引对象的长度。

如果提供了 [indexable]，它就是该可索引对象。

[name] 是索引值对应的参数名，默认为 "index"，如果无效索引并非来自某个参数，可以设为 null 以在错误字符串中省略名称。

如果提供了 [message]，它会包含在错误字符串中。

如果 [index] 是有效索引，则返回 [index]。

## 实例属性

### indexable

[invalidValue] 并非其有效索引的那个可索引对象。

例如可以是 [List] 或 [String]，二者都支持基于索引的操作。

### length

错误发生时 [indexable] 的长度。
