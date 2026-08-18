---
title: int
slug: int-class
---

整数。

`int` 的默认实现是 64 位二进制补码整数，运算结果在溢出时会回绕到该范围内。

**注意：** 编译成 JavaScript 时，整数被限制在能被双精度浮点数精确表示的值范围内。可用的整数值包括 -2^53 到 2^53 之间的所有整数，以及一些量级更大的整数，其中包括一些大于 2^63 的整数。因此，[int] 类中运算符和方法的行为在 Dart VM 与编译成 JavaScript 的 Dart 代码之间有时会不同。例如，位运算符在编译成 JavaScript 时会把操作数截断为 32 位整数。

类不能继承（extend）、实现（implement）或混入（mix in）`int`。

**另请参阅：**

- [num]，[int] 的超类。
- [内置数字类型](https://dart.dev/language/built-in-types#numbers)
- [数字表示](https://dart.dev/resources/language/number-representation)

## 构造函数

### fromEnvironment

```dart
const int.fromEnvironment(String name, {int defaultValue = 0})
```

编译配置环境中 [name] 对应的整数值。

编译配置环境由编译或运行 Dart 程序的外部工具提供。该环境是一组字符串键到其关联字符串值的映射。在同一个程序中，与某个 [name] 关联的字符串值（或该值缺失这一事实）必须在所有对 [String.fromEnvironment]、`int.fromEnvironment`、[bool.fromEnvironment] 和 [bool.hasEnvironment] 的调用中保持一致。可以用 [String.fromEnvironment] 直接访问这些字符串值。

此构造函数查找 [name] 对应的字符串值，然后尝试按照与 [int.parse]/[int.tryParse] 相同的语法规则将其解析为整数。也就是说，它接受十进制数字，也接受带 `0x` 前缀的十六进制数字，并且接受前导负号。如果编译配置环境中没有与 [name] 关联的值，或者关联的字符串值无法解析为整数，则该构造函数调用的值就是 [defaultValue] 整数，其默认值为整数 0。

结果实际上等价于：

```dart template:expression
int.tryParse(const String.fromEnvironment(name, defaultValue: ""))
    ?? defaultValue
```

只是该构造函数调用可以是一个常量值。

示例：

```dart
const defaultPort = int.fromEnvironment("defaultPort", defaultValue: 80);
```

要检查某个值是否存在，可使用 [bool.hasEnvironment]。示例：

```dart
const int? maybeDeclared = bool.hasEnvironment("defaultPort")
    ? int.fromEnvironment("defaultPort")
    : null;
```

在同一个程序中，与某个 [name] 关联的字符串值（或该值缺失这一事实）必须在所有对 [String.fromEnvironment]、`int.fromEnvironment`、[bool.fromEnvironment] 和 [bool.hasEnvironment] 的调用中保持一致。

只有以 `const` 方式调用时，才保证此构造函数能正常工作。在某些运行时可以访问编译器选项的平台上，非常量调用也可能有效，但大多数提前编译（ahead-of-time）的平台不具备这一信息。

## 静态方法

### parse

```dart
int parse(String source, {int? radix})
```

将 [source] 解析为一个（可能带符号的）整数字面量，并返回其值。

[source] 必须是由 [radix] 进制数字组成的非空序列，可选带一个负号或正号（"-" 或 "+"）前缀。

[radix] 必须在 2 到 36 之间。所用的数字先是十进制数字 0~~9，然后是字母 "a"~~"z"，对应值为 10 到 35。也接受与小写字母取值相同的大写字母。

如果未给出 [radix]，则默认为 10。在这种情况下，[source] 中的数字也可以以 `0x` 开头，此时该数字会被解释为十六进制整数字面量。当 `int` 由 64 位有符号整数实现时，十六进制整数字面量可以表示大于 2<sup>63</sup> 的值，此时该值会按 _无符号_ 数解析，得到的结果是对应的有符号整数值。

对于任意整数 `n` 和有效进制 `r`，可以保证 `n == int.parse(n.toRadixString(r), radix: r)`。

如果 [source] 字符串不包含有效的整数字面量（可选带符号前缀），则会抛出 [FormatException]。

与其抛出并立即捕获 [FormatException]，不如改用 [tryParse] 来处理可能出现的解析错误。

示例：

```dart
var value = int.tryParse(text);
if (value == null) {
  // 处理该问题
  // ...
}
```

### tryParse

```dart
int? tryParse(String source, {int? radix})
```

将 [source] 解析为一个（可能带符号的）整数字面量。

与 [parse] 类似，但在类似的调用 [parse] 会抛出 [FormatException] 的情况下，此函数会返回 `null`。

示例：

```dart
print(int.tryParse('2021')); // 2021
print(int.tryParse('1f')); // null
// From binary (base 2) value.
print(int.tryParse('1100', radix: 2)); // 12
print(int.tryParse('00011111', radix: 2)); // 31
print(int.tryParse('011111100101', radix: 2)); // 2021
// From octal (base 8) value.
print(int.tryParse('14', radix: 8)); // 12
print(int.tryParse('37', radix: 8)); // 31
print(int.tryParse('3745', radix: 8)); // 2021
// From hexadecimal (base 16) value.
print(int.tryParse('c', radix: 16)); // 12
print(int.tryParse('1f', radix: 16)); // 31
print(int.tryParse('7e5', radix: 16)); // 2021
// From base 35 value.
print(int.tryParse('y1', radix: 35)); // 1191 == 34 * 35 + 1
print(int.tryParse('z1', radix: 35)); // null
// From base 36 value.
print(int.tryParse('y1', radix: 36)); // 1225 == 34 * 36 + 1
print(int.tryParse('z1', radix: 36)); // 1261 == 35 * 36 + 1
```

## 实例属性

### bitLength

no setter
返回存储此整数所需的最小位数。

该位数不包括符号位，因此对非负（无符号）值给出的是其自然长度。对负值取补码后，返回的是第一个与符号位不同的位所在的位置。

要计算把该值作为有符号数存储所需的位数，需加 1，即使用 `x.bitLength + 1`。

```dart
x.bitLength == (-x-1).bitLength;

3.bitLength == 2;     // 00000011
2.bitLength == 2;     // 00000010
1.bitLength == 1;     // 00000001
0.bitLength == 0;     // 00000000
(-1).bitLength == 0;  // 11111111
(-2).bitLength == 1;  // 11111110
(-3).bitLength == 2;  // 11111101
(-4).bitLength == 2;  // 11111100
```

### isEven

no setter
当且仅当此整数为偶数时返回 true。

### isOdd

no setter
当且仅当此整数为奇数时返回 true。

### oneBitCount

no setter
此整数的二进制表示中 `1` 位的个数。

在 JavaScript 平台上，只使用最低有效的 32 位。在原生平台上，直接使用 64 位有符号整数。

"1 位计数"是指该整数的二进制表示中数字 `1` 的个数。负整数的 1 位数量，取决于该平台用于位运算的整数大小（原生平台为 64 位，web 平台为 32 位）。`n.oneBitCount + (~n).oneBitCount` 的值始终等于该平台用于位运算的整数大小（在 web 平台上，至少当该值最初是一个 32 位整数时如此）。

```dart
0.oneBitCount;    // 0
1.oneBitCount;    // 1
7.oneBitCount;    // 3
(-1).oneBitCount; // 64 on native, 32 on the web
```

### sign

no setter
返回此整数的符号。

零返回 0，小于零的值返回 -1，大于零的值返回 +1。

### trailingZeroBitCount

no setter
此整数的二进制表示中末尾（最低有效位方向）连续 0 位的个数。

在 JavaScript 平台上，只使用最低有效的 32 位。在原生平台上，直接使用 64 位有符号整数。

"末尾零位计数"是该整数的二进制表示中最低有效的 1 位所在的位置。如果该整数为零，则该值为该平台用于位运算的整数大小（原生平台为 64 位，web 平台为 32 位）。

```dart
1.trailingZeroBitCount;  // 0
2.trailingZeroBitCount;  // 1
8.trailingZeroBitCount;  // 3
0.trailingZeroBitCount;  // 64 on native, 32 on the web
```

## 实例方法

### abs

```dart
int abs()
```

返回此整数的绝对值。

对于任意整数 `value`，结果与 `value < 0 ? -value : value` 相同。

整数溢出可能导致 `-value` 的结果仍为负数。

### ceil

```dart
int ceil()
```

返回 `this`。

### ceilToDouble

```dart
double ceilToDouble()
```

返回 `this.toDouble()`。

### floor

```dart
int floor()
```

返回 `this`。

### floorToDouble

```dart
double floorToDouble()
```

返回 `this.toDouble()`。

### gcd

```dart
int gcd(int other)
```

返回此整数与 [other] 的最大公约数。

如果两数中有非零的，结果是能同时整除 `this` 和 `other` 的数值上最大的整数。

最大公约数与顺序无关，因此 `x.gcd(y)` 总是与 `y.gcd(x)` 相同。

对于任意整数 `x`，`x.gcd(x)` 就是 `x.abs()`。

如果 `this` 和 `other` 都是零，结果也是零。

示例：

```dart
print(4.gcd(2)); // 2
print(8.gcd(4)); // 4
print(10.gcd(12)); // 2
print(10.gcd(0)); // 10
print((-2).gcd(-3)); // 1
```

### modInverse

```dart
int modInverse(int modulus)
```

返回此整数模 [modulus] 的模乘法逆元。

[modulus] 必须为正数。

如果不存在模逆元，则视为错误。

### modPow

```dart
int modPow(int exponent, int modulus)
```

返回此整数的 [exponent] 次幂对 [modulus] 取模的结果。

[exponent] 必须为非负数，[modulus] 必须为正数。

### round

```dart
int round()
```

返回 `this`。

### roundToDouble

```dart
double roundToDouble()
```

返回 `this.toDouble()`。

### toRadixString

```dart
String toRadixString(int radix)
```

将此 [int] 转换为以给定 [radix] 进制表示的字符串。

在该字符串表示中，大于 "9" 的数字用小写字母表示，"a" 表示 10，"z" 表示 35。

[radix] 参数必须是 2 到 36 之间的整数。

示例：

```dart
// Binary (base 2).
print(12.toRadixString(2)); // 1100
print(31.toRadixString(2)); // 11111
print(2021.toRadixString(2)); // 11111100101
print((-12).toRadixString(2)); // -1100
// Octal (base 8).
print(12.toRadixString(8)); // 14
print(31.toRadixString(8)); // 37
print(2021.toRadixString(8)); // 3745
// Hexadecimal (base 16).
print(12.toRadixString(16)); // c
print(31.toRadixString(16)); // 1f
print(2021.toRadixString(16)); // 7e5
// Base 36.
print((35 * 36 + 1).toRadixString(36)); // z1
```

### toSigned

```dart
int toSigned(int width)
```

返回此整数最低有效的 [width] 位，并将保留的最高位扩展为符号位。这等同于用有符号二进制补码表示，将该值截断为 [width] 位。返回值在所有高于 [width] 的位上都具有相同的位值。

```dart
                         //     V--sign bit-V
16.toSigned(5) == -16;   //  00010000 -> 11110000
239.toSigned(5) == 15;   //  11101111 -> 00001111
                         //     ^           ^
```

此操作可用于模拟低级语言中的算术运算。例如，要递增一个 8 位有符号数：

```dart
q = (q + 1).toSigned(8);
```

`q` 会从 `0` 计数到 `127`，然后回绕到 `-128`，再重新计数回到 `127`。

如果输入值在不截断的情况下即可容纳于 [width] 位内，结果与输入相同。避免截断 `x` 所需的最小位宽为 `x.bitLength + 1`，即：

```dart
x == x.toSigned(x.bitLength + 1);
```

### toString

```dart
String toString()
```

返回此整数的字符串表示形式。

返回的字符串可以被 [parse] 解析。对于任意 `int` 类型的 `i`，可以保证 `i == int.parse(i.toString())`。

### toUnsigned

```dart
int toUnsigned(int width)
```

以非负数（即无符号表示）的形式，返回此整数最低有效的 [width] 位。返回值在所有高于 [width] 的位上都为零。

```dart
(-1).toUnsigned(5) == 31   // 11111111  ->  00011111
```

此操作可用于模拟低级语言中的算术运算。例如，要递增一个 8 位数：

```dart
q = (q + 1).toUnsigned(8);
```

`q` 会从 `0` 计数到 `255`，然后回绕到 `0`。

如果输入在不截断的情况下即可容纳于 [width] 位内，结果与输入相同。避免截断 `x` 所需的最小位宽由 `x.bitLength` 给出，即：

```dart
x == x.toUnsigned(x.bitLength);
```

### truncate

```dart
int truncate()
```

返回 `this`。

### truncateToDouble

```dart
double truncateToDouble()
```

返回 `this.toDouble()`。

## 操作符

### &

```dart
int operator &(int other)
```

按位与运算符。

将 `this` 和 [other] 都视为足够大的二进制补码整数，结果中只有在 `this` 和 [other] 中都被置位的位才会被置位。

如果两个操作数都是负数，结果为负；否则结果为非负。

```dart
print((2 & 1).toRadixString(2)); // 0010 & 0001 -> 0000
print((3 & 1).toRadixString(2)); // 0011 & 0001 -> 0001
print((10 & 2).toRadixString(2)); // 1010 & 0010 -> 0010
```

### -

```dart
int operator -()
```

返回此整数的负值。

对整数取负的结果总是符号相反，零除外——零取负仍是其自身。

### <<

```dart
int operator <<(int shiftAmount)
```

将此整数的位向左移动 [shiftAmount] 位。

左移会使数值变大，效果相当于将该数乘以 `pow(2, shiftAmount)`。

结果的大小没有限制。可能有必要用一个合适的掩码，配合 "and" 运算符来限制中间值的大小。

如果 [shiftAmount] 为负数，则视为错误。

示例：

```dart
print((3 << 1).toRadixString(2)); // 0011 -> 0110
print((9 << 2).toRadixString(2)); // 1001 -> 100100
print((10 << 3).toRadixString(2)); // 1010 -> 1010000
```

### >>

```dart
int operator >>(int shiftAmount)
```

将此整数的位向右移动 [shiftAmount] 位。

右移会使数值变小，并丢弃最低有效位，效果相当于除以 `pow(2, shiftAmount)` 的整数除法。

如果 [shiftAmount] 为负数，则视为错误。

示例：

```dart
print((3 >> 1).toRadixString(2)); // 0011 -> 0001
print((9 >> 2).toRadixString(2)); // 1001 -> 0010
print((10 >> 3).toRadixString(2)); // 1010 -> 0001
print((-6 >> 2).toRadixString); // 111...1010 -> 111...1110 == -2
print((-85 >> 3).toRadixString); // 111...10101011 -> 111...11110101 == -11
```

### >>>

```dart
int operator >>>(int shiftAmount)
```

按位无符号右移 [shiftAmount] 位。

最低有效的 [shiftAmount] 位会被丢弃，剩余的位（如果有）向下移动，新的最高有效位以 0 填充。

[shiftAmount] 必须为非负数。

示例：

```dart
print((3 >>> 1).toRadixString(2)); // 0011 -> 0001
print((9 >>> 2).toRadixString(2)); // 1001 -> 0010
print(((-9) >>> 2).toRadixString(2)); // 111...1011 -> 001...1110 (> 0)
```

### ^

```dart
int operator ^(int other)
```

按位异或运算符。

将 `this` 和 [other] 都视为足够大的二进制补码整数，结果中被置位的位，是那些在 `this` 和 [other] 中只有一个被置位（而非两者都被置位）的位。

如果两个操作数符号相同，结果为非负；否则结果为负。

示例：

```dart
print((2 ^ 1).toRadixString(2)); //  0010 ^ 0001 -> 0011
print((3 ^ 1).toRadixString(2)); //  0011 ^ 0001 -> 0010
print((10 ^ 2).toRadixString(2)); //  1010 ^ 0010 -> 1000
```

### |

```dart
int operator |(int other)
```

按位或运算符。

将 `this` 和 [other] 都视为足够大的二进制补码整数，结果中被置位的位，是那些在 `this` 或 [other] 中任一被置位的位。

如果两个操作数都是非负数，结果为非负；否则结果为负。

示例：

```dart
print((2 | 1).toRadixString(2)); // 0010 | 0001 -> 0011
print((3 | 1).toRadixString(2)); // 0011 | 0001 -> 0011
print((10 | 2).toRadixString(2)); // 1010 | 0010 -> 1010
```

### ~

```dart
int operator ~()
```

按位取反运算符。

将 `this` 视为足够大的二进制补码整数，结果中被置位的位与其相反。

此运算会将任意整数 `x` 映射为 `-x - 1`。
