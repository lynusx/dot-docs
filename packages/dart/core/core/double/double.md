---
title: double
slug: double-class
---

双精度浮点数。

Dart 中 double 的表示形式，包含 double 特有的常量和运算，以及从 [num] 继承而来、针对 double 特化的运算。Dart 的 double 是符合 IEEE 754 标准的 64 位浮点数。

[double] 类型具有"传染性"：对 [double] 进行运算，结果依然是 [double]。

类如果试图继承或实现 double，将产生编译期错误。

**另请参阅：**

- [num]，[double] 的父类。
- [内置数字类型](https://dart.dev/language/built-in-types#numbers)
- [数字表示方式](https://dart.dev/resources/language/number-representation)

## 静态方法

### parse

```dart
double parse(String source)
```

将 [source] 解析为 double 字面量并返回其值。

接受一个可选的符号（`+` 或 `-`），后接字符串 `"Infinity"`、字符串 `"NaN"`，或一个浮点数表示形式。浮点数表示形式由尾数和可选的指数部分组成。尾数可以是一个小数点（`.`）后接一串十进制数字，也可以是一串数字，后面可选地跟一个小数点以及可选的更多数字。（可选的）指数部分由字符 `e` 或 `E`、一个可选的符号以及一个或多个数字组成。[source] 不能为 `null`。

开头和结尾的空白字符会被忽略。

如果 [source] 字符串不是有效的 double 字面量，抛出 [FormatException]。

与其抛出 [FormatException] 后立即捕获，不如改用 [tryParse] 来处理可能的解析错误。

可接受的字符串示例：

```
"3.14"
"  3.14 \xA0"
"0."
".0"
"-1.e3"
"1234E+7"
"+.12e-9"
"-NaN"
```

### tryParse

```dart
double? tryParse(String source)
```

将 [source] 解析为 double 字面量并返回其值。

与 [parse] 类似，区别在于此函数对无效输入返回 `null`，而不是抛出异常。

示例：

```dart
var value = double.tryParse('3.14'); // 3.14
value = double.tryParse('  3.14 \xA0'); // 3.14
value = double.tryParse('0.'); // 0.0
value = double.tryParse('.0'); // 0.0
value = double.tryParse('-1.e3'); // -1000.0
value = double.tryParse('1234E+7'); // 12340000000.0
value = double.tryParse('+.12e-9'); // 1.2e-10
value = double.tryParse('-NaN'); // NaN
value = double.tryParse('0xFF'); // null
value = double.tryParse(double.infinity.toString()); // Infinity
```

## 实例属性

### sign

no setter
该 double 数值的正负号。

如果值小于零，返回 -1.0；如果值大于零，返回 +1.0；如果值为 -0.0、0.0 或 NaN，则返回该值本身。

## 实例方法

### ceil

```dart
int ceil()
```

返回不小于此数的最小整数。

向正无穷方向舍入。

如果此数不是有限值（NaN 或无穷大），抛出 [UnsupportedError]。

```dart
print(1.99999.ceil()); // 2
print(2.0.ceil()); // 2
print(2.00001.ceil()); // 3
print((-1.99999).ceil()); // -1
print((-2.0).ceil()); // -2
print((-2.00001).ceil()); // -2
```

### ceilToDouble

```dart
double ceilToDouble()
```

返回不小于 `this` 的最小整数值 double。

如果 this 本身已经是整数值的 double（包括 `-0.0`），或者不是有限值，则原样返回该值。

就舍入而言，`-0.0` 被视为小于 `0.0`。对于范围在 `-1.0 < d < 0.0` 内的数 `d`，结果为 `-0.0`。

```dart
print(1.99999.ceilToDouble()); // 2.0
print(2.0.ceilToDouble()); // 2.0
print(2.00001.ceilToDouble()); // 3.0
print((-1.99999).ceilToDouble()); // -1.0
print((-2.0).ceilToDouble()); // -2.0
print((-2.00001).ceilToDouble()); // -2.0
```

### floor

```dart
int floor()
```

返回不大于此数的最大整数。

向负无穷方向舍入。

如果此数不是有限值（NaN 或无穷大），抛出 [UnsupportedError]。

```dart
print(1.99999.floor()); // 1
print(2.0.floor()); // 2
print(2.99999.floor()); // 2
print((-1.99999).floor()); // -2
print((-2.0).floor()); // -2
print((-2.00001).floor()); // -3
```

### floorToDouble

```dart
double floorToDouble()
```

返回不大于 `this` 的最大整数值 double。

如果 this 本身已经是整数值的 double（包括 `-0.0`），或者不是有限值，则原样返回该值。

就舍入而言，`-0.0` 被视为小于 `0.0`。对于范围在 `0.0 < d < 1.0` 内的数 `d`，结果为 `0.0`。

```dart
print(1.99999.floorToDouble()); // 1.0
print(2.0.floorToDouble()); // 2.0
print(2.99999.floorToDouble()); // 2.0
print((-1.99999).floorToDouble()); // -2.0
print((-2.0).floorToDouble()); // -2.0
print((-2.00001).floorToDouble()); // -3.0
```

### round

```dart
int round()
```

返回最接近此数的整数。

当不存在唯一最接近的整数时，向远离零的方向舍入：`(3.5).round() == 4`，`(-3.5).round() == -4`。

如果此数不是有限值（NaN 或无穷大），抛出 [UnsupportedError]。

```dart
print(3.0.round()); // 3
print(3.25.round()); // 3
print(3.5.round()); // 4
print(3.75.round()); // 4
print((-3.5).round()); // -4
```

### roundToDouble

```dart
double roundToDouble()
```

返回最接近 `this` 的整数值 double。

当不存在唯一最接近的整数时，向远离零的方向舍入：`(3.5).roundToDouble() == 4`，`(-3.5).roundToDouble() == -4`。

如果 this 本身已经是整数值的 double（包括 `-0.0`），或者不是有限值，则原样返回该值。

就舍入而言，`-0.0` 被视为小于 `0.0`，因此 `-0.0` 被认为比 `0.0` 更接近负数。这意味着对于范围在 `-0.5 < d < 0.0` 内的值 `d`，结果为 `-0.0`。

```dart
print(3.0.roundToDouble()); // 3.0
print(3.25.roundToDouble()); // 3.0
print(3.5.roundToDouble()); // 4.0
print(3.75.roundToDouble()); // 4.0
print((-3.5).roundToDouble()); // -4.0
```

### toString

```dart
String toString()
```

提供此 [double] 值的字符串表示形式。

该表示形式是一个数字字面量，其数学值最接近的 double 值正是此 [double]。

对于非数值（Not-a-Number），返回 `"NaN"`；对于正无穷和负无穷，分别返回 `"Infinity"` 和 `"-Infinity"`；对于负零，返回 `"-0.0"`。

对于所有 double 值 `d`，将其转换为字符串后再解析回来，会得到相同的值：`d == double.parse(d.toString())`（`d` 为 NaN 时除外）。

### truncate

```dart
int truncate()
```

返回舍弃此数小数部分后得到的整数。

向零方向舍入。

如果此数不是有限值（NaN 或无穷大），抛出 [UnsupportedError]。

```dart
print(2.00001.truncate()); // 2
print(1.99999.truncate()); // 1
print(0.5.truncate()); // 0
print((-0.5).truncate()); // 0
print((-1.5).truncate()); // -1
print((-2.5).truncate()); // -2
```

### truncateToDouble

```dart
double truncateToDouble()
```

返回舍弃 `this` 的小数部分后得到的整数值 double。

如果 this 本身已经是整数值的 double（包括 `-0.0`），或者不是有限值，则原样返回该值。

就舍入而言，`-0.0` 被视为小于 `0.0`。对于范围在 `-1.0 < d < 0.0` 内的数 `d`，结果为 `-0.0`；对于范围在 `0.0 < d < 1.0` 内的数，结果为 `0.0`。

```dart
print(2.5.truncateToDouble()); // 2.0
print(2.00001.truncateToDouble()); // 2.0
print(1.99999.truncateToDouble()); // 1.0
print(0.5.truncateToDouble()); // 0.0
print((-0.5).truncateToDouble()); // -0.0
print((-1.5).truncateToDouble()); // -1.0
print((-2.5).truncateToDouble()); // -2.0
```
