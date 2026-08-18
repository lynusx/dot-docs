---
title: RangeError
slug: RangeError-class
---

因参数值超出可接受范围而抛出的错误。

## 构造函数

### new

```dart
RangeError(message)
```

使用给定的 [message] 创建一个新的 [RangeError]。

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

创建一个新的 [RangeError]，说明 [index] 不是 [indexable] 的有效索引。

可选的 [name] 可指定持有无效值的参数名，[message] 可覆盖默认的错误描述。

[length] 是错误发生时 [indexable] 的长度。如果省略 `length`，默认为 `indexable.length`。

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

为超出有效范围的值创建一个新的 [RangeError]。

允许的范围是从 [minValue] 到 [maxValue]（含两端）。如果 `minValue` 或 `maxValue` 为 `null`，则该方向的范围视为无穷。

对于从 0 到某个长度、末尾排除在外的范围，请改用 [RangeError.index]。

可选的 [name] 可指定持有无效值的参数名，[message] 可覆盖默认的错误描述。

### value

```dart
RangeError.value(num value, [String? name, String? message])
```

为给定的 [value] 创建一个带有消息的新 [RangeError]。

可选的 [name] 可指定持有无效值的参数名，[message] 可覆盖默认的错误描述。

## 静态方法

### checkNotNegative

```dart
int checkNotNegative(int value, [String? name, String? message])
```

检查整数值是否为非负数。

如果值为负数则抛出异常。

如果提供了 [name] 或 [message]，会分别用作抛出错误的参数名和消息文本。如果省略 [name]，默认为 `index`。

如果 [value] 非负，则返回该值。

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

检查 [index] 是否为某个可索引对象的有效索引。

如果 [index] 不是 [indexable] 的有效索引则抛出异常。

可索引对象是指拥有 `length` 属性，且其索引运算符 `[]` 在 `0 <= index < length` 时可接受该索引的对象。

如果提供了 [name] 或 [message]，会分别用作抛出错误的参数名和消息文本。如果省略 [name]，默认为 `"index"`。

如果提供了 [length]，会将其用作该可索引对象的长度，否则长度通过 `indexable.length` 获取。

如果 [index] 是有效索引，则返回 [index]。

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

检查某个范围是否表示一个可索引对象的切片。

如果该范围对于给定 [length] 的可索引对象无效则抛出异常。对于长度为 [length] 的可索引对象，

范围有效当且仅当 `0 <= [start] <= [end] <= [length]`。`end` 为 `null` 时视为等同于 `length`。

[startName] 和 [endName] 默认分别为 `"start"` 和 `"end"`。

返回实际的 `end` 值：如果 `end` 为 `null` 则返回 `length`，否则返回 `end`。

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

检查整数 [value] 是否位于指定区间内。

如果 [value] 不在该区间内则抛出异常。该区间为 [minValue] 到 [maxValue]（含两端）。

如果提供了 [name] 或 [message]，会分别用作抛出错误的参数名和消息文本。

如果 [value] 在该区间内，则返回该值。

## 实例属性

### end

[value] 允许取的最大值。

### start

[value] 允许取的最小值。
