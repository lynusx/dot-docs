---
title: Latin1Codec
slug: Latin1Codec-class
---

[Latin1Codec] 用于将字符串编码为 ISO Latin-1（即 ISO-8859-1）字节，并将 Latin-1 字节解码为字符串。

## 构造函数

### new

```dart
const Latin1Codec({bool _allowInvalid = false})
```

实例化一个新的 [Latin1Codec]。

如果 [_allowInvalid] 为 true，[decode] 方法以及 [decoder] 返回的转换器将默认允许无效值。无效值会被解码为 Unicode 替换字符（U+FFFD）。调用 [decode] 方法时可以覆盖此默认行为。

编码器不会接受无效（非 Latin-1）字符。

## 实例属性

### name

无 setter
此编解码器的名称为 "iso-8859-1"。

## 实例方法

### decode

```dart
String decode(List<int> bytes, {bool? allowInvalid})
```

将 Latin-1 字节（[bytes]，一个由无符号 8 位整数组成的列表）解码为对应的字符串。

如果 [bytes] 包含不在 0 到 255 范围内的值，解码器最终会抛出 [FormatException]。

如果未提供 [allowInvalid]，则默认使用创建此 [Latin1Codec] 时所用的值。
