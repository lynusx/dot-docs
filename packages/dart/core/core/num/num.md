---
title: num
slug: num-class
---

整数或浮点数。

除 [int] 或 [double] 之外的任何类型试图扩展或实现 `num`，都是编译时错误。

**参见：**

- [int]：整数。
- [double]：双精度浮点数。
- [内置数值类型](https://dart.dev/language/built-in-types#numbers)
- [数值表示](https://dart.dev/resources/language/number-representation)

## 静态方法

### parse

```dart
num parse(String input, [@deprecated num onError(String input)?])
```

将包含数字字面量的字符串解析为数字。

此方法首先尝试将 [input] 按整数读取（类似于不带进制的 [int.parse]）。如果失败，会尝试将 [input] 按双精度浮点数解析（类似于 [double.parse]）。如果仍然失败，则抛出 [FormatException]。

与其抛出并立即捕获 [FormatException]，不如改用 [tryParse] 来处理可能的解析错误。

对于任意数字 `n`，此函数满足 `identical(n, num.parse(n.toString()))`（当 `n` 是带 payload 的 NaN `double` 时除外）。

[onError] 参数已弃用，将来会被移除。应使用 `num.tryParse(string) ?? (...)`，而不是 `num.parse(string, (string) { ... })`。

示例：

```dart
var value = num.parse('2021'); // 2021
value = num.parse('3.14'); // 3.14
value = num.parse('  3.14 \xA0'); // 3.14
value = num.parse('0.'); // 0.0
value = num.parse('.0'); // 0.0
value = num.parse('-1.e3'); // -1000.0
value = num.parse('1234E+7'); // 12340000000.0
value = num.parse('+.12e-9'); // 1.2e-10
value = num.parse('-NaN'); // NaN
value = num.parse('0xFF'); // 255
value = num.parse(double.infinity.toString()); // Infinity
value = num.parse('1f'); // Throws.
```

### tryParse

```dart
num? tryParse(String input)
```

将包含数字字面量的字符串解析为数字。

与 [parse] 类似，区别在于此函数对无效输入返回 `null`，而不是抛出异常。

示例：

```dart
var value = num.tryParse('2021'); // 2021
value = num.tryParse('3.14'); // 3.14
value = num.tryParse('  3.14 \xA0'); // 3.14
value = num.tryParse('0.'); // 0.0
value = num.tryParse('.0'); // 0.0
value = num.tryParse('-1.e3'); // -1000.0
value = num.tryParse('1234E+7'); // 12340000000.0
value = num.tryParse('+.12e-9'); // 1.2e-10
value = num.tryParse('-NaN'); // NaN
value = num.tryParse('0xFF'); // 255
value = num.tryParse(double.infinity.toString()); // Infinity
value = num.tryParse('1f'); // null
```

## 实例属性

### hashCode

no setter
返回数值的哈希码。

哈希码与相等性兼容。对于数值相同的 [int] 和 [double]，返回相同的值；因此双精度浮点数的正零和负零也返回相同的值。

NaN 值的哈希码不做任何保证。

### isFinite

no setter
此数字是否有限。

唯一的非有限数字是 NaN 值、正无穷大和负无穷大。所有整数都是有限的。

所有数字都恰好满足 [isInfinite]、`isFinite` 和 [isNaN] 三者之一。

### isInfinite

no setter
此数字是否为正无穷大或负无穷大。

只有 [double.infinity] 和 [double.negativeInfinity] 满足此条件。

所有数字都恰好满足 `isInfinite`、[isFinite] 和 [isNaN] 三者之一。

### isNaN

no setter
此数字是否为 Not-a-Number（非数字）值。

如果此数字是 [double.nan] 值或任何其他可能的 [double] NaN 值，则为 `true`。如果此数字是整数、有限双精度浮点数或无限双精度浮点数（[double.infinity] 或 [double.negativeInfinity]），则为 `false`。

所有数字都恰好满足 [isInfinite]、[isFinite] 和 `isNaN` 三者之一。

### isNegative

no setter
此数字是否为负数。

如果一个数字小于零，或者它是双精度浮点数 `-0.0`，则该数字为负数。这排除了像 [double.nan] 这样的 NaN 值被视为负数的情况。

### sign

no setter
根据此数字的符号和数值，返回负一、零或正一。

如果此数字小于零，则值为负一；如果此数字大于零，则值为正一；如果此数字等于零，则值为零。

如果此数字是 [double] 的 NaN 值，则返回 NaN。

返回值的类型与此数字相同。对于双精度浮点数，`(-0.0).sign` 为 `-0.0`。

结果满足：

```dart
n == n.sign * n.abs()
```

对所有数字 `n` 成立（NaN 除外，因为 NaN 不 `==` 于自身）。

## 实例方法

### abs

```dart
num abs()
```

此数字的绝对值。

如果值为非负数，绝对值就是该值本身；如果值为负数，绝对值则是 `-value`。

整数溢出可能导致 `-value` 的结果仍为负数。

```dart
print((2).abs()); // 2
print((-2.5).abs()); // 2.5
```

### ceil

```dart
int ceil()
```

不小于 `this` 的最小整数。

将小数部分向正无穷方向舍入。

数字必须是有限的（参见 [isFinite]）。

如果值大于可表示的最大正整数，结果为该最大正整数。如果值小于可表示的最大负整数，结果为该最大负整数。

### ceilToDouble

```dart
double ceilToDouble()
```

返回不小于 `this` 的最小整数值双精度浮点数。

如果 `this` 已经是整数值的双精度浮点数（包括 `-0.0`），或者是非有限的双精度浮点数值，则原样返回。

出于舍入的目的，`-0.0` 被视为小于 `0.0`。范围 `-1.0 < d < 0.0` 中的数字 `d` 会返回 `-0.0`。

### clamp

```dart
num clamp(num lowerLimit, num upperLimit)
```

返回被限制在 [lowerLimit]-[upperLimit] 范围内的此 [num]。

比较使用 [compareTo] 进行，因此会考虑 `-0.0`。这也意味着 [double.nan] 被视为最大的双精度浮点数值。

参数 [lowerLimit] 和 [upperLimit] 必须构成一个有效范围，满足 `lowerLimit.compareTo(upperLimit) <= 0`。

示例：

```dart
var result = 10.5.clamp(5, 10.0); // 10.0
result = 0.75.clamp(5, 10.0); // 5
result = (-10).clamp(-5, 5.0); // -5
result = (-0.0).clamp(-5, 5.0); // -0.0
```

### compareTo

```dart
int compareTo(num other)
```

将此数字与 `other` 比较。

如果 `this` 小于 `other`，返回负数；如果两者相等，返回零；如果 `this` 大于 `other`，返回正数。

此方法表示的顺序是 [num] 值的全序关系。所有不同的双精度浮点数互不相等，所有不同的整数也互不相等，但如果整数与双精度浮点数具有相同的数值，则两者相等。

对于双精度浮点数，`compareTo` 操作与 [operator==]、[operator<] 和 [operator>] 给出的偏序关系不同。例如，IEEE 双精度浮点数规定 `0.0 == -0.0`，并且所有针对 NaN 的比较操作都返回 false。

此函数为双精度浮点数强加了一个完整的顺序。使用 `compareTo` 时，以下性质成立：

- 所有 NaN 值都被视为相等，且大于任何数值。
- -0.0 小于 0.0（以及整数 0），但大于任何非零的负值。
- 负无穷大小于所有其他值，正无穷大大于所有非 NaN 值。
- 所有其他值按其数值进行比较。

示例：

```dart
print(1.compareTo(2)); // => -1
print(2.compareTo(1)); // => 1
print(1.compareTo(1)); // => 0

// The following comparisons yield different results than the
// corresponding comparison operators.
print((-0.0).compareTo(0.0));  // => -1
print(double.nan.compareTo(double.nan));  // => 0
print(double.infinity.compareTo(double.nan)); // => -1

// -0.0, and NaN comparison operators have rules imposed by the IEEE
// standard.
print(-0.0 == 0.0); // => true
print(double.nan == double.nan);  // => false
print(double.infinity < double.nan);  // => false
print(double.nan < double.infinity);  // => false
print(double.nan == double.infinity);  // => false
```

### floor

```dart
int floor()
```

不大于此数字的最大整数。

将小数部分向负无穷方向舍入。

数字必须是有限的（参见 [isFinite]）。

如果值大于可表示的最大正整数，结果为该最大正整数。如果值小于可表示的最大负整数，结果为该最大负整数。

### floorToDouble

```dart
double floorToDouble()
```

返回不大于 `this` 的最大整数值双精度浮点数。

如果 `this` 已经是整数值的双精度浮点数（包括 `-0.0`），或者是非有限的双精度浮点数值，则原样返回。

出于舍入的目的，`-0.0` 被视为小于 `0.0`。范围 `0.0 < d < 1.0` 中的数字 `d` 会返回 `0.0`。

### remainder

```dart
num remainder(num other)
```

`this` 除以 [other] 的截断除法余数。

此操作的结果 `r` 满足：`this == (this ~/ other) * other + r`。因此，余数 `r` 与被除数 `this` 具有相同的符号。

如果此数字和 [other] 都是整数，结果为 [int]，行为如 [int.remainder] 所述；否则结果为 [double]。

示例：

```dart
print(5.remainder(3)); // 2
print(-5.remainder(3)); // -2
print(5.remainder(-3)); // 2
print(-5.remainder(-3)); // -2
```

### round

```dart
int round()
```

最接近此数字的整数。

如果不存在最接近的整数（即处于两个整数正中间），则向远离零的方向舍入：`(3.5).round() == 4`，`(-3.5).round() == -4`。

数字必须是有限的（参见 [isFinite]）。

如果值大于可表示的最大正整数，结果为该最大正整数。如果值小于可表示的最大负整数，结果为该最大负整数。

### roundToDouble

```dart
double roundToDouble()
```

最接近此值的整数值双精度浮点数。

如果不存在最接近的整数，则向远离零的方向舍入：`(3.5).roundToDouble() == 4`，`(-3.5).roundToDouble() == -4`。

如果 `this` 已经是整数值的双精度浮点数（包括 `-0.0`），或者是非有限的双精度浮点数值，则原样返回。

出于舍入的目的，`-0.0` 被视为小于 `0.0`，因此 `-0.0` 被视为比 `0.0` 更接近负数。这意味着对于范围 `-0.5 < d < 0.0` 中的值 `d`，结果为 `-0.0`。

### toDouble

```dart
double toDouble()
```

将此数字表示为 [double]。

如果整数无法被精确表示为 [double]，则返回近似值。

### toInt

```dart
int toInt()
```

将此 [num] 截断为整数，并将结果作为 [int] 返回。

等价于 [truncate]。

### toString

```dart
String toString()
```

能正确表示此数字的最短字符串。

范围在 `10^-6`（含）到 `10^21`（不含）之间的所有 [double] 都会被转换为小数点后至少有一位数字的十进制表示。对于其他所有双精度浮点数（`NaN` 或 `Infinity` 等特殊值除外），此方法返回指数表示形式（参见 [toStringAsExponential]）。

对于 [double.nan] 返回 `"NaN"`，对于 [double.infinity] 返回 `"Infinity"`，对于 [double.negativeInfinity] 返回 `"-Infinity"`。

[int] 会被转换为不带小数点的十进制表示。

示例：

```dart
(0.000001).toString();  // "0.000001"
(0.0000001).toString(); // "1e-7"
(111111111111111111111.0).toString();  // "111111111111111110000.0"
(100000000000000000000.0).toString();  // "100000000000000000000.0"
(1000000000000000000000.0).toString(); // "1e+21"
(1111111111111111111111.0).toString(); // "1.1111111111111111e+21"
1.toString(); // "1"
111111111111111111111.toString();  // "111111111111111110000"
100000000000000000000.toString();  // "100000000000000000000"
1000000000000000000000.toString(); // "1000000000000000000000"
1111111111111111111111.toString(); // "1111111111111111111111"
1.234e5.toString();   // 123400
1234.5e6.toString();  // 1234500000
12.345e67.toString(); // 1.2345e+68
```

注意：如果返回的字符串已足够精确地唯一标识输入数字，则转换过程可能对输出进行舍入。例如，[double] 值 `9e59` 最精确的表示等于 `"899999999999999918767229449717619953810131273674690656206848"`，但此方法返回更短（但仍能唯一标识）的 `"9e59"`。

### toStringAsExponential

```dart
String toStringAsExponential([int? fractionDigits])
```

此数字的指数字符串表示形式。

在计算字符串表示之前，会先将此数字转换为 [double]。

如果给定了 [fractionDigits]，它必须是满足 `0 <= fractionDigits <= 20` 的整数。此时字符串在小数点后恰好包含 [fractionDigits] 位数字。否则，如果未给定该参数，返回的字符串使用能准确表示此数字的最少位数。

如果 [fractionDigits] 等于 0，则省略小数点。示例：

```dart
1.toStringAsExponential();       // 1e+0
1.toStringAsExponential(3);      // 1.000e+0
123456.toStringAsExponential();  // 1.23456e+5
123456.toStringAsExponential(3); // 1.235e+5
123.toStringAsExponential(0);    // 1e+2
```

### toStringAsFixed

```dart
String toStringAsFixed(int fractionDigits)
```

此数字的定点小数字符串表示形式。

在计算字符串表示之前，会先按 [toDouble] 将此数字转换为 [double]。

如果 `this` 的绝对值大于或等于 `10^21`，此方法将返回由 `this.toStringAsExponential()` 计算出的指数表示形式。否则，结果是小数点后恰好有 [fractionDigits] 位数字的最接近字符串表示。如果 [fractionDigits] 等于 0，则省略小数点。

参数 [fractionDigits] 必须是满足 `0 <= fractionDigits <= 20` 的整数。

示例：

```dart
1.toStringAsFixed(3);  // 1.000
(4321.12345678).toStringAsFixed(3);  // 4321.123
(4321.12345678).toStringAsFixed(5);  // 4321.12346
123456789012345.toStringAsFixed(3);  // 123456789012345.000
10000000000000000.toStringAsFixed(4); // 10000000000000000.0000
5.25.toStringAsFixed(0); // 5
```

### toStringAsPrecision

```dart
String toStringAsPrecision(int precision)
```

具有 [precision] 位有效数字的字符串表示形式。

将此数字转换为 [double]，并返回该值具有恰好 [precision] 位有效数字的字符串表示。

参数 [precision] 必须是满足 `1 <= precision <= 21` 的整数。

示例：

```dart
1.toStringAsPrecision(2);       // 1.0
1e15.toStringAsPrecision(3);    // 1.00e+15
1234567.toStringAsPrecision(3); // 1.23e+6
1234567.toStringAsPrecision(9); // 1234567.00
12345678901234567890.toStringAsPrecision(20); // 12345678901234567168
12345678901234567890.toStringAsPrecision(14); // 1.2345678901235e+19
0.00000012345.toStringAsPrecision(15); // 1.23450000000000e-7
0.0000012345.toStringAsPrecision(15);  // 0.00000123450000000000
```

### truncate

```dart
int truncate()
```

丢弃 `this` 的所有小数位后得到的整数。

将小数部分向零方向舍入。

数字必须是有限的（参见 [isFinite]）。

如果值大于可表示的最大正整数，结果为该最大正整数。如果值小于可表示的最大负整数，结果为该最大负整数。

### truncateToDouble

```dart
double truncateToDouble()
```

返回丢弃 `this` 的双精度浮点数值中所有小数位后得到的整数值双精度浮点数。

如果 `this` 已经是整数值的双精度浮点数（包括 `-0.0`），或者是非有限的双精度浮点数值，则原样返回。

出于舍入的目的，`-0.0` 被视为小于 `0.0`。范围 `-1.0 < d < 0.0` 中的数字 `d` 会返回 `-0.0`，范围 `0.0 < d < 1.0` 中的数字会返回 `0.0`。

## 操作符

### %

```dart
num operator %(num other)
```

此数字对 [other] 的欧几里得取模运算。

返回欧几里得除法的余数。两个整数 `a` 和 `b` 的欧几里得除法产生两个整数 `q` 和 `r`，满足 `a == b * q + r` 且 `0 <= r < b.abs()`。

欧几里得除法仅对整数定义，但可以很容易地扩展到双精度浮点数。在这种情况下，`q` 仍为整数，但 `r` 可能是仍满足 `0 <= r < |b|` 的非整数值。

返回值 `r` 的符号始终为正。

有关截断除法的余数，参见 [remainder]。

如果此数字和 [other] 都是整数，结果为 [int]，行为如 [int.%] 所述；否则结果为 [double]。

示例：

```dart
print(5 % 3); // 2
print(-5 % 3); // 1
print(5 % -3); // 2
print(-5 % -3); // 1
```

### *

```dart
num operator *(num other)
```

将此数字与 [other] 相乘。

如果此数字和 [other] 都是整数，结果为 [int]，行为如 [int.*] 所述；否则结果为 [double]。

### +

```dart
num operator +(num other)
```

将 [other] 加到此数字上。

如果此数字和 [other] 都是整数，结果为 [int]，行为如 [int.+] 所述；否则结果为 [double]。

### -

```dart
num operator -(num other)
```

从此数字中减去 [other]。

如果此数字和 [other] 都是整数，结果为 [int]，行为如 [int.-] 所述；否则结果为 [double]。

### -

```dart
num operator -()
```

此值的负值。

一个数字的负值，是与该数字（`int` 或 `double`）同类型的数字，表示该数字数值的负数（即用零减去该数字所得的结果），前提是该值 _存在_。

对双精度浮点数取负，会得到一个与原始值大小相同（`number.abs() == (-number).abs()`）但符号相反（`-(number.sign) == (-number).sign`）的数字。

对整数取负，即 `-number`，等价于用零减去它，即 `0 - number`。

（这两条性质通常对另一种类型也成立，但存在少数边界情况例外。）

### /

```dart
double operator /(num other)
```

用此数字除以 [other]。

### <

```dart
bool operator <(num other)
```

此数字在数值上是否小于 [other]。

如果此数字小于 [other]，返回 `true`。如果此数字大于或等于 [other]，或者任一值是像 [double.nan] 这样的 NaN 值，返回 `false`。

### <=

```dart
bool operator <=(num other)
```

此数字在数值上是否小于或等于 [other]。

如果此数字小于或等于 [other]，返回 `true`。如果此数字大于 [other]，或者任一值是像 [double.nan] 这样的 NaN 值，返回 `false`。

### ==

```dart
bool operator ==(Object other)
```

检测此值在数值上是否等于 `other`。

如果两个操作数都是 [double]，则当它们具有相同表示时相等，但以下情况除外：

- 正零和负零（0.0 和 -0.0）被视为相等，它们的数值都为零。
- NaN 不等于任何值，包括 NaN 自身。如果任一操作数是 NaN，结果始终为 false。

如果一个操作数是 [double]、另一个是 [int]，则当该双精度浮点数具有整数值（有限且没有小数部分）且两者数值相同时，两者相等。

如果两个操作数都是整数，则当它们值相同时相等。

如果 [other] 不是 [num]，返回 false。

请注意，NaN 的行为是非自反的。这意味着双精度浮点数的相等性不是一种严格的等价关系，而 `operator==` 通常要求满足这一点。在 [HashSet] 等场景中使用 NaN 将无法正常工作。此行为遵循标准的 IEEE-754 双精度浮点数相等性规则。

如果可以避免 NaN 值，其余的双精度浮点数确实具有严格的等价关系，可以安全使用。

使用 [compareTo] 进行比较可以区分零和负零，并将 NaN 值视为相等。

### >

```dart
bool operator >(num other)
```

此数字在数值上是否大于 [other]。

如果此数字大于 [other]，返回 `true`。如果此数字小于或等于 [other]，或者任一值是像 [double.nan] 这样的 NaN 值，返回 `false`。

### >=

```dart
bool operator >=(num other)
```

此数字在数值上是否大于或等于 [other]。

如果此数字大于或等于 [other]，返回 `true`。如果此数字小于 [other]，或者任一值是像 [double.nan] 这样的 NaN 值，返回 `false`。

### ~/

```dart
int operator ~/(num other)
```

截断除法运算符。

对此数字执行除以 [other] 的截断除法。截断除法是指将带小数的结果向零方向舍入为整数的除法。

如果两个操作数都是 [int]，则 [other] 不得为零。此时 `a ~/ b` 与 `a.remainder(b)` 相对应，满足 `a == (a ~/ b) * b + a.remainder(b)`。

如果任一操作数是 [double]，则另一操作数会先被转换为双精度浮点数，再进行除法和结果截断。此时 `a ~/ b` 等价于 `(a / b).truncate()`。这意味着双精度浮点数除法的中间结果必须是有限整数（不能是无穷大或 [double.nan]）。
