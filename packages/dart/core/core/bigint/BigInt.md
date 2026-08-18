---
title: BigInt
slug: BigInt-class
---

任意大小的整数值。

大整数是带符号的，可以拥有任意数量的有效数字，仅受内存限制。

要从给定的数字创建大整数，使用 [BigInt.from]。

```dart
var bigInteger = BigInt.from(-1); // -1
bigInteger = BigInt.from(0.9999); // 0
bigInteger = BigInt.from(-10.99); // -10
bigInteger = BigInt.from(0x7FFFFFFFFFFFFFFF); // 9223372036854775807
bigInteger = BigInt.from(1e+30); // 1000000000000000019884624838656
```

要从字符串解析出一个大整数值，使用 [parse] 或 [tryParse]。

```dart
var value = BigInt.parse('0x1ffffffffffffffff'); // 36893488147419103231
value = BigInt.parse('12345678901234567890'); // 12345678901234567890
```

要检查某个大整数能否在不损失精度的情况下表示为 [int]，使用 [isValidInt]。

```dart continued
print(bigNumber.isValidInt); // false
```

要将大整数转换为 [int]，使用 [toInt]；要将大整数转换为 [double]，使用 [toDouble]。

```dart
var bigValue = BigInt.from(10).pow(3);
print(bigValue.isValidInt); // true
print(bigValue.toInt()); // 1000
print(bigValue.toDouble()); // 1000.0
```

**另请参阅：**

- [int]：整数。
- [double]：双精度浮点数。
- [num]：[int] 和 [double] 的父类。
- [内置数字类型](https://dart.dev/language/built-in-types#numbers)
- [数字表示方式](https://dart.dev/resources/language/number-representation)

## 构造函数

### from

```dart
BigInt.from(num value)
```

根据给定的数字 [value] 创建大整数。

示例：

```dart
var bigInteger = BigInt.from(1); // 1
bigInteger = BigInt.from(0.9999); // 0
bigInteger = BigInt.from(-10.99); // -10
```

## 静态属性

### one

no setter
数值为 1 的大整数。

### two

no setter
数值为 2 的大整数。

### zero

no setter
数值为 0 的大整数。

## 静态方法

### parse

```dart
BigInt parse(String source, {int? radix})
```

将 [source] 解析为一个可能带符号的整数字面量，并返回其值。

[source] 必须是一个非空的、以 [radix] 为基数的数字序列，前面可以有一个可选的负号或正号（`-` 或 `+`）。

[radix] 必须在 2 到 36 的范围内。所用的数字先是十进制数字 0 到 9，然后是字母 'a' 到 'z'，对应值为 10 到 35。也接受与小写字母对应值相同的大写字母。

如果未提供 [radix]，默认为 10。此时，[source] 中的数字也可以以 `0x` 开头，此时该数字会被解释为十六进制字面量——实际效果相当于忽略 `0x` 前缀，同时把基数设为 16。

对任意整数 `n` 和基数 `r`，都能保证 `n == int.parse(n.toRadixString(r), radix: r)`。

如果 [source] 不是有效的整数字面量（可选地带有符号），抛出 [FormatException]。示例：

```dart
print(BigInt.parse('-12345678901234567890')); // -12345678901234567890
print(BigInt.parse('0xFF')); // 255
print(BigInt.parse('0xffffffffffffffff')); // 18446744073709551615

// 来自二进制（基数 2）的值。
print(BigInt.parse('1100', radix: 2)); // 12
print(BigInt.parse('00011111', radix: 2)); // 31
print(BigInt.parse('011111100101', radix: 2)); // 2021
// 来自八进制（基数 8）的值。
print(BigInt.parse('14', radix: 8)); // 12
print(BigInt.parse('37', radix: 8)); // 31
print(BigInt.parse('3745', radix: 8)); // 2021
// 来自十六进制（基数 16）的值。
print(BigInt.parse('c', radix: 16)); // 12
print(BigInt.parse('1f', radix: 16)); // 31
print(BigInt.parse('7e5', radix: 16)); // 2021
// 来自基数 35 的值。
print(BigInt.parse('y1', radix: 35)); // 1191 == 34 * 35 + 1
print(BigInt.parse('z1', radix: 35)); // 抛出异常。
// 来自基数 36 的值。
print(BigInt.parse('y1', radix: 36)); // 1225 == 34 * 36 + 1
print(BigInt.parse('z1', radix: 36)); // 1261 == 35 * 36 + 1
```

### tryParse

```dart
BigInt? tryParse(String source, {int? radix})
```

将 [source] 解析为一个可能带符号的整数字面量，并返回其值。

与 [parse] 类似，区别在于输入无效时此方法返回 `null`。

示例：

```dart
print(BigInt.tryParse('-12345678901234567890')); // -12345678901234567890
print(BigInt.tryParse('0xFF')); // 255
print(BigInt.tryParse('0xffffffffffffffff')); // 18446744073709551615

// 来自二进制（基数 2）的值。
print(BigInt.tryParse('1100', radix: 2)); // 12
print(BigInt.tryParse('00011111', radix: 2)); // 31
print(BigInt.tryParse('011111100101', radix: 2)); // 2021
// 来自八进制（基数 8）的值。
print(BigInt.tryParse('14', radix: 8)); // 12
print(BigInt.tryParse('37', radix: 8)); // 31
print(BigInt.tryParse('3745', radix: 8)); // 2021
// 来自十六进制（基数 16）的值。
print(BigInt.tryParse('c', radix: 16)); // 12
print(BigInt.tryParse('1f', radix: 16)); // 31
print(BigInt.tryParse('7e5', radix: 16)); // 2021
// 来自基数 35 的值。
print(BigInt.tryParse('y1', radix: 35)); // 1191 == 34 * 35 + 1
print(BigInt.tryParse('z1', radix: 35)); // null
// 来自基数 36 的值。
print(BigInt.tryParse('y1', radix: 36)); // 1225 == 34 * 36 + 1
print(BigInt.tryParse('z1', radix: 36)); // 1261 == 35 * 36 + 1
```

## 实例属性

### bitLength

no setter
返回存储此大整数所需的最少位数。

该位数不包含符号位，这给出了非负（无符号）值的自然长度。对于负值，会通过补码运算返回第一个与符号位不同的比特位的位置。

要计算以有符号方式存储该值所需的位数，加一即可，即使用 `x.bitLength + 1`。

```dart
x.bitLength == (-x-1).bitLength;

BigInt.from(3).bitLength == 2;   // 00000011
BigInt.from(2).bitLength == 2;   // 00000010
BigInt.from(1).bitLength == 1;   // 00000001
BigInt.from(0).bitLength == 0;   // 00000000
BigInt.from(-1).bitLength == 0;  // 11111111
BigInt.from(-2).bitLength == 1;  // 11111110
BigInt.from(-3).bitLength == 2;  // 11111101
BigInt.from(-4).bitLength == 2;  // 11111100
```

### isEven

no setter
此大整数是否为偶数。

### isNegative

no setter
此数是否为负。

### isOdd

no setter
此大整数是否为奇数。

### isValidInt

no setter
此大整数能否在不损失精度的情况下表示为 `int`。

**警告：** 由于整数精度上的差异，此函数在 dart2js、dev compiler 和 VM 上可能给出不同的结果。

示例：

```dart
var bigNumber = BigInt.parse('100000000000000000000000');
print(bigNumber.isValidInt); // false

var value = BigInt.parse('0xFF'); // 255
print(value.isValidInt); // true
```

### sign

no setter
返回此大整数的符号。

零返回 0，小于零的值返回 -1，大于零的值返回 +1。

## 实例方法

### abs

```dart
BigInt abs()
```

返回此整数的绝对值。

对任意整数 `x`，结果与 `x < 0 ? -x : x` 相同。

### compareTo

```dart
int compareTo(BigInt other)
```

将此值与 `other` 比较。

如果 `this` 小于 `other`，返回负数；如果相等，返回零；如果 `this` 大于 `other`，返回正数。

示例：

```dart
print(BigInt.from(1).compareTo(BigInt.from(2))); // => -1
print(BigInt.from(2).compareTo(BigInt.from(1))); // => 1
print(BigInt.from(1).compareTo(BigInt.from(1))); // => 0
```

### gcd

```dart
BigInt gcd(BigInt other)
```

返回此大整数与 [other] 的最大公约数。

如果两数中有非零值，结果就是能同时整除 `this` 和 `other` 的数值最大的整数。

最大公约数与运算顺序无关，因此 `x.gcd(y)` 与 `y.gcd(x)` 总是相同的。

对任意整数 `x`，`x.gcd(x)` 等于 `x.abs()`。

如果 `this` 和 `other` 都为零，结果也为零。

示例：

```dart
print(BigInt.from(4).gcd(BigInt.from(2))); // 2
print(BigInt.from(8).gcd(BigInt.from(4))); // 4
print(BigInt.from(10).gcd(BigInt.from(12))); // 2
print(BigInt.from(10).gcd(BigInt.from(10))); // 10
print(BigInt.from(-2).gcd(BigInt.from(-3))); // 1
```

### modInverse

```dart
BigInt modInverse(BigInt modulus)
```

返回此大整数关于模数 [modulus] 的模逆元。

[modulus] 必须为正数。

如果模逆元不存在，则视为错误。

### modPow

```dart
BigInt modPow(BigInt exponent, BigInt modulus)
```

返回此整数的 [exponent] 次幂对 [modulus] 取模的结果。

[exponent] 必须为非负数，[modulus] 必须为正数。

### pow

```dart
BigInt pow(int exponent)
```

返回 `this` 的 [exponent] 次幂。

如果 [exponent] 等于 0，返回 [one]。

否则 [exponent] 必须为正数。

结果始终等于此数的 [exponent] 次幂的数学结果，仅受可用内存限制。

示例：

```dart
var value = BigInt.from(1000);
print(value.pow(0)); // 1
print(value.pow(1)); // 1000
print(value.pow(2)); // 1000000
print(value.pow(3)); // 1000000000
print(value.pow(4)); // 1000000000000
print(value.pow(5)); // 1000000000000000
print(value.pow(6)); // 1000000000000000000
print(value.pow(7)); // 1000000000000000000000
print(value.pow(8)); // 1000000000000000000000000
```

### remainder

```dart
BigInt remainder(BigInt other)
```

返回 `this` 除以 [other] 做截断除法的余数。

该运算的结果 `r` 满足：`this == (this ~/ other) * other + r`。因此，余数 `r` 与被除数 `this` 的符号相同。

示例：

```dart
print(BigInt.from(5).remainder(BigInt.from(3))); // 2
print(BigInt.from(-5).remainder(BigInt.from(3))); // -2
print(BigInt.from(5).remainder(BigInt.from(-3))); // 2
print(BigInt.from(-5).remainder(BigInt.from(-3))); // -2
```

### toDouble

```dart
double toDouble()
```

将此 [BigInt] 作为 [double] 返回。

如果该数无法用 [double] 精确表示，则返回一个近似值。对于数值极大的整数，这个近似值可能是无穷大。

示例：

```dart
var bigNumber = BigInt.parse('100000000000000000000000');
print(bigNumber.toDouble()); // 1e+23
```

### toInt

```dart
int toInt()
```

将此 [BigInt] 作为 [int] 返回。

如果该数超出范围，会被限制到 int 能表示的最大值（或最小值）。

**警告：** 由于整数精度上的差异，这种截断行为在 Web 和原生平台上表现不同。

示例：

```dart
var bigNumber = BigInt.parse('100000000000000000000000');
print(bigNumber.isValidInt); // false
print(bigNumber.toInt()); // 9223372036854775807
```

### toRadixString

```dart
String toRadixString(int radix)
```

将此 [BigInt] 转换为以给定 [radix] 为基数的字符串表示形式。

在字符串表示中，大于 '9' 的数字用小写字母表示，'a' 对应 10，'z' 对应 35。

[radix] 实参必须是 2 到 36 范围内的整数。

示例：

```dart
// 二进制（基数 2）。
print(BigInt.from(12).toRadixString(2)); // 1100
print(BigInt.from(31).toRadixString(2)); // 11111
print(BigInt.from(2021).toRadixString(2)); // 11111100101
print(BigInt.from(-12).toRadixString(2)); // -1100
// 八进制（基数 8）。
print(BigInt.from(12).toRadixString(8)); // 14
print(BigInt.from(31).toRadixString(8)); // 37
print(BigInt.from(2021).toRadixString(8)); // 3745
// 十六进制（基数 16）。
print(BigInt.from(12).toRadixString(16)); // c
print(BigInt.from(31).toRadixString(16)); // 1f
print(BigInt.from(2021).toRadixString(16)); // 7e5
// 基数 36。
print(BigInt.from(35 * 36 + 1).toRadixString(36)); // z1
```

### toSigned

```dart
BigInt toSigned(int width)
```

返回此整数最低有效的 [width] 位，并将保留的最高位扩展为符号位。这等价于使用有符号二进制补码表示，把该值截断为 [width] 位。返回值在高于 [width] 的所有位上，取值都相同。

```dart
var big15 = BigInt.from(15);
var big16 = BigInt.from(16);
var big239 = BigInt.from(239);
                               //     V--符号位--V
big16.toSigned(5) == -big16;   //  00010000 -> 11110000
big239.toSigned(5) == big15;   //  11101111 -> 00001111
                               //     ^           ^
```

此操作可用于模拟低级语言中的算术运算。例如，对一个 8 位有符号量执行自增：

```dart
q = (q + 1).toSigned(8);
```

`q` 会从 `0` 计数到 `127`，然后回绕到 `-128`，再计数回到 `127`。

如果输入值在 [width] 位内可以不经截断地表示，结果与输入相同。避免截断 `x` 所需的最小位数为 `x.bitLength + 1`，即：

```dart
x == x.toSigned(x.bitLength + 1);
```

### toString

```dart
String toString()
```

返回此整数的字符串表示形式。

返回的字符串可以被 [parse] 解析。对任意 `BigInt` 值 `i`，都能保证 `i == BigInt.parse(i.toString())`。

示例：

```dart
var bigNumber = BigInt.parse('100000000000000000000000');
print(bigNumber.toString()); // "100000000000000000000000"
```

### toUnsigned

```dart
BigInt toUnsigned(int width)
```

将此大整数最低有效的 [width] 位作为一个非负数（即无符号表示形式）返回。返回值在高于 [width] 的所有位上均为零。

```dart
BigInt.from(-1).toUnsigned(5) == 31   // 11111111  ->  00011111
```

此操作可用于模拟低级语言中的算术运算。例如，对一个 8 位量执行自增：

```dart
q = (q + 1).toUnsigned(8);
```

`q` 会从 `0` 计数到 `255`，然后回绕到 `0`。

如果输入值在 [width] 位内可以不经截断地表示，结果与输入相同。避免截断 `x` 所需的最小位数由 `x.bitLength` 给出，即：

```dart
x == x.toUnsigned(x.bitLength);
```

## 操作符

### %

```dart
BigInt operator %(BigInt other)
```

欧几里得取模运算符。

返回欧几里得除法的余数。两个整数 `a` 和 `b` 的欧几里得除法会得到两个整数 `q` 和 `r`，满足 `a == b * q + r` 且 `0 <= r < b.abs()`。

返回值 `r` 的符号始终为正。

有关截断除法的余数，参见 [remainder]。

示例：

```dart
print(BigInt.from(5) % BigInt.from(3)); // 2
print(BigInt.from(-5) % BigInt.from(3)); // 1
print(BigInt.from(5) % BigInt.from(-3)); // 2
print(BigInt.from(-5) % BigInt.from(-3)); // 1
```

### &

```dart
BigInt operator &(BigInt other)
```

按位与运算符。

将 `this` 和 [other] 都视为足够大的二进制补码整数，结果中某一位为 1，当且仅当该位在 `this` 和 [other] 中都为 1。

如果两个操作数都为负，结果为负；否则结果为非负。

### *

```dart
BigInt operator *(BigInt other)
```

将此大整数与 [other] 相乘。

结果同样是一个大整数。

### +

```dart
BigInt operator +(BigInt other)
```

将 [other] 加到此大整数上。

结果同样是一个大整数。

### -

```dart
BigInt operator -()
```

返回此整数的相反数。

对整数取反的结果符号总是相反，零除外——零取反后仍是零。

### -

```dart
BigInt operator -(BigInt other)
```

从此大整数中减去 [other]。

结果同样是一个大整数。

### /

```dart
double operator /(BigInt other)
```

浮点除法运算符。

与 [int] 上的同名运算符类似，此运算会先分别对此大整数和 [other] 执行 [toDouble]，再对得到的两个值执行 [double.operator/]，并返回结果。

**注意：** 最初的 [toDouble] 转换可能会损失精度。

示例：

```dart
print(BigInt.from(1) / BigInt.from(2)); // 0.5
print(BigInt.from(1.99999) / BigInt.from(2)); // 0.5
```

### <

```dart
bool operator <(BigInt other)
```

此大整数在数值上是否小于 [other]。

### <<

```dart
BigInt operator <<(int shiftAmount)
```

将此整数的比特位左移 [shiftAmount] 位。

左移会使数值变大，效果相当于把该数乘以 `pow(2, shiftIndex)`。

结果的大小没有限制，如有需要可以配合 "and" 运算符使用合适的掩码来限制中间值。

如果 [shiftAmount] 为负，则视为错误。

### <=

```dart
bool operator <=(BigInt other)
```

[other] 在数值上是否大于此大整数。

### >

```dart
bool operator >(BigInt other)
```

此大整数在数值上是否大于 [other]。

### >=

```dart
bool operator >=(BigInt other)
```

[other] 在数值上是否小于此大整数。

### >>

```dart
BigInt operator >>(int shiftAmount)
```

将此整数的比特位右移 [shiftAmount] 位。

右移会使数值变小并丢弃最低有效位，效果相当于对该数做除以 `pow(2, shiftIndex)` 的整数除法。

如果 [shiftAmount] 为负，则视为错误。

### ^

```dart
BigInt operator ^(BigInt other)
```

按位异或运算符。

将 `this` 和 [other] 都视为足够大的二进制补码整数，结果中某一位为 1，当且仅当该位在 `this` 和 [other] 中恰好一个为 1。

如果两个操作数符号相同，结果为非负；否则结果为负。

### |

```dart
BigInt operator |(BigInt other)
```

按位或运算符。

将 `this` 和 [other] 都视为足够大的二进制补码整数，结果中某一位为 1，当且仅当该位在 `this` 或 [other] 中至少有一个为 1。

如果两个操作数都为非负，结果为非负；否则结果为负。

### ~

```dart
BigInt operator ~()
```

按位取反运算符。

将 `this` 视为足够大的二进制补码整数，结果中每一位都与原来相反。

此运算会把任意整数 `x` 映射到 `-x - 1`。

### ~/

```dart
BigInt operator ~/(BigInt other)
```

截断整数除法运算符。

执行截断整数除法，余数会被丢弃。

可以使用 [remainder] 方法计算余数。

示例：

```dart
var seven = BigInt.from(7);
var three = BigInt.from(3);
seven ~/ three;    // => 2
(-seven) ~/ three; // => -2
seven ~/ -three;   // => -2
seven.remainder(three);    // => 1
(-seven).remainder(three); // => -1
seven.remainder(-three);   // => 1
```
