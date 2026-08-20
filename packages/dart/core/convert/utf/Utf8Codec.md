---
title: Utf8Codec
slug: Utf8Codec-class
---

[Utf8Codec] 用于将字符串编码为 UTF-8 码元（字节），并将 UTF-8 码元解码为字符串。

## 构造函数

### new

```dart
const Utf8Codec({bool _allowMalformed = false})
```

实例化一个新的 [Utf8Codec]。

可选参数 [_allowMalformed] 定义了 [decoder]（以及 [decode]）处理无效或未终止字符序列的方式。

如果为 `true`（且在方法调用时未被覆盖），[decode] 和 [decoder] 会将无效（或未终止）的字节序列替换为 Unicode 替换字符 `U+FFFD`（�）；否则会抛出 [FormatException]。

## 实例属性

### name

无 setter
此编解码器的名称为 "utf-8"。

## 实例方法

### decode

```dart
String decode(List<int> codeUnits, {bool? allowMalformed})
```

将 UTF-8 码元（[codeUnits]，一个由无符号 8 位整数组成的列表）解码为对应的字符串。

如果 [codeUnits] 以 [unicodeBomCharacterRune] 的编码开头，则该字符会被丢弃。

如果 [allowMalformed] 为 `true`，解码器会将无效（或未终止）的字符序列替换为 Unicode 替换字符 `U+FFFD`（�）；否则会抛出 [FormatException]。

如果未提供 [allowMalformed]，则默认使用实例化 `this` 时所用的 `allowMalformed` 值。

### encode

```dart
Uint8List encode(String string)
```

将 [string] 编码为 UTF-8。
