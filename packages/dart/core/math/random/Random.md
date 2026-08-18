---
title: Random
slug: Random-class
---

一个用于生成随机 bool、int 或 double 值的生成器。

默认实现提供一串伪随机比特流，不适用于加密用途。

出于加密用途，请使用 [Random.secure] 构造函数。

要创建一个在 0（含）到 max（不含）范围内均匀分布的非负随机整数，使用 [nextInt(int max)]。

```dart
var intValue = Random().nextInt(10); // 值 >= 0 且 < 10。
intValue = Random().nextInt(100) + 50; // 值 >= 50 且 < 150。
```

要创建一个在 0.0（含）到 1.0（不含）范围内均匀分布的非负随机浮点值，使用 [nextDouble]。

```dart
var doubleValue = Random().nextDouble(); // 值 >= 0.0 且 < 1.0。
doubleValue = Random().nextDouble() * 256; // 值 >= 0.0 且 < 256.0。
```

要创建一个随机布尔值，使用 [nextBool]。

```dart
var boolValue = Random().nextBool(); // true 或 false，概率相等。
```

## 构造函数

### new

```dart
Random([int? seed])
```

创建一个随机数生成器。

可选参数 [seed] 用于初始化生成器的内部状态。该库随机流的具体实现可能在不同版本间发生变化。

### secure

```dart
Random.secure()
```

创建一个加密安全的随机数生成器。

如果程序无法提供加密安全的随机数来源，则抛出 [UnsupportedError]。

## 实例方法

### nextBool

```dart
bool nextBool()
```

生成一个随机布尔值。

示例：

```dart
var boolValue = Random().nextBool(); // true 或 false，概率相等。
```

### nextDouble

```dart
double nextDouble()
```

生成一个在 0.0（含）到 1.0（不含）范围内均匀分布的非负随机浮点值。

示例：

```dart
var doubleValue = Random().nextDouble(); // 值 >= 0.0 且 < 1.0。
doubleValue = Random().nextDouble() * 256; // 值 >= 0.0 且 < 256.0。
```

### nextInt

```dart
int nextInt(int max)
```

生成一个在 0（含）到 [max]（不含）范围内均匀分布的非负随机整数。

实现说明：默认实现支持 [max] 取值范围为 1 到 (1<<32)（含）。

示例：

```dart
var intValue = Random().nextInt(10); // Value is >= 0 and < 10.
intValue = Random().nextInt(100) + 50; // Value is >= 50 and < 150.
```
