---
title: Int32x4
slug: Int32x4-class
---

Int32x4 及其相关运算。

Int32x4 在“通道（lane）”中存储 4 个 32 位位掩码，这些通道分别为 “x”“y”“z” 和 “w”。

## 静态属性

### xxxx

传给 [shuffle] 或 [shuffleMix] 的掩码。

## 实例属性

### flagW

无 setter
提取出的 w 值。0 返回 false，其他任何值返回 true。

### flagX

无 setter
提取出的 x 值。0 返回 false，其他任何值返回 true。

### flagY

无 setter
提取出的 y 值。0 返回 false，其他任何值返回 true。

### flagZ

无 setter
提取出的 z 值。0 返回 false，其他任何值返回 true。

### signMask

无 setter
提取每个通道的最高位，并将其放入结果的低 4 位中。“x” 通道对应第 0 位，“y” 通道对应第 1 位，“z” 通道对应第 2 位，“w” 通道对应第 3 位。

### w

无 setter
从 w 通道提取 32 位掩码。

### x

无 setter
从 x 通道提取 32 位掩码。

### y

无 setter
从 y 通道提取 32 位掩码。

### z

无 setter
从 z 通道提取 32 位掩码。

## 实例方法

### select

```dart
Float32x4 select(Float32x4 trueValue, Float32x4 falseValue)
```

根据此 [Int32x4] 位掩码合并 [trueValue] 和 [falseValue]：当此 [Int32x4] 中的位为 1 时，选取 [trueValue] 中的位；当此 [Int32x4] 中的位为 0 时，选取 [falseValue] 中的位。

### shuffle

```dart
Int32x4 shuffle(int mask)
```

重新排列各通道的值。[mask] 必须是 256 个 shuffle 常量之一。

### shuffleMix

```dart
Int32x4 shuffleMix(Int32x4 other, int mask)
```

重新排列此 [Int32x4] 与 [other] 中各通道的值。返回的 Int32x4 的 XY 通道来自此 [Int32x4]，ZW 通道来自 [other]，使用与 [shuffle] 相同的 [mask]。

### withFlagW

```dart
Int32x4 withFlagW(bool w)
```

返回一个从此 [Int32x4] 复制而来的新 [Int32x4]，并带有新的 w 值。

### withFlagX

```dart
Int32x4 withFlagX(bool x)
```

返回一个从此 [Int32x4] 复制而来的新 [Int32x4]，并带有新的 x 值。

### withFlagY

```dart
Int32x4 withFlagY(bool y)
```

返回一个从此 [Int32x4] 复制而来的新 [Int32x4]，并带有新的 y 值。

### withFlagZ

```dart
Int32x4 withFlagZ(bool z)
```

返回一个从此 [Int32x4] 复制而来的新 [Int32x4]，并带有新的 z 值。

### withW

```dart
Int32x4 withW(int w)
```

返回一个从此 [Int32x4] 复制而来的新 [Int32x4]，并带有新的 w 值。

### withX

```dart
Int32x4 withX(int x)
```

返回一个从此 [Int32x4] 复制而来的新 [Int32x4]，并带有新的 x 值。

### withY

```dart
Int32x4 withY(int y)
```

返回一个从此 [Int32x4] 复制而来的新 [Int32x4]，并带有新的 y 值。

### withZ

```dart
Int32x4 withZ(int z)
```

返回一个从此 [Int32x4] 复制而来的新 [Int32x4]，并带有新的 z 值。

## 操作符

### &

```dart
Int32x4 operator &(Int32x4 other)
```

按位与运算符。

### +

```dart
Int32x4 operator +(Int32x4 other)
```

加法运算符。

### -

```dart
Int32x4 operator -(Int32x4 other)
```

减法运算符。

### ^

```dart
Int32x4 operator ^(Int32x4 other)
```

按位异或运算符。

### |

```dart
Int32x4 operator |(Int32x4 other)
```

按位或运算符。
</content>
