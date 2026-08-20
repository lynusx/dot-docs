---
title: Float64x2
slug: Float64x2-class
---

Float64x2 不可变值类型及其相关运算。

Float64x2 在“通道（lane）”中存储 2 个 64 位浮点值，这些通道分别为 “x” 和 “y”。

如果某个类尝试继承或实现 `Float64x2`，则会产生编译时错误。

## 构造函数

### fromFloat32x4

```dart
Float64x2.fromFloat32x4(Float32x4 v)
```

使用来自 [v] 的 “x” 和 “y” 通道。

## 实例属性

### signMask

无 setter
提取每个通道的符号位，并将其放入结果的低 2 位中。“x” 通道对应第 0 位，“y” 通道对应第 1 位。

### x

无 setter
提取出的 x 值。

### y

无 setter
提取出的 y 值。

## 实例方法

### abs

```dart
Float64x2 abs()
```

此 [Float64x2] 按通道计算的绝对值。

### clamp

```dart
Float64x2 clamp(Float64x2 lowerLimit, Float64x2 upperLimit)
```

按通道将此 [Float64x2] 钳制在 [lowerLimit] 至 [upperLimit] 范围内。

### max

```dart
Float64x2 max(Float64x2 other)
```

此 [Float64x2] 与 [other] 按通道比较后的最大值。

### min

```dart
Float64x2 min(Float64x2 other)
```

此 [Float64x2] 与 [other] 按通道比较后的最小值。

### scale

```dart
Float64x2 scale(double s)
```

返回此 [Float64x2] 的一个副本，其中每个通道都按 [s] 缩放。等价于 this * new Float64x2.splat(s)。

### sqrt

```dart
Float64x2 sqrt()
```

此 [Float64x2] 按通道计算的平方根。

### withX

```dart
Float64x2 withX(double x)
```

返回一个从此 [Float64x2] 复制而来的新 [Float64x2]，并带有新的 x 值。

### withY

```dart
Float64x2 withY(double y)
```

返回一个从此 [Float64x2] 复制而来的新 [Float64x2]，并带有新的 y 值。

## 操作符

### *

```dart
Float64x2 operator *(Float64x2 other)
```

乘法运算符。

### +

```dart
Float64x2 operator +(Float64x2 other)
```

加法运算符。

### -

```dart
Float64x2 operator -()
```

取负运算符。

### -

```dart
Float64x2 operator -(Float64x2 other)
```

减法运算符。

### /

```dart
Float64x2 operator /(Float64x2 other)
```

除法运算符。
</content>
