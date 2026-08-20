---
title: Utf8Decoder
slug: Utf8Decoder-class
---

此类用于将 UTF-8 码元（由无符号 8 位整数组成的列表）转换为字符串。

示例：

```dart
final utf8Decoder = utf8.decoder;
const encodedBytes = [
  195, 142, 195, 177, 197, 163, 195, 169, 114, 195, 177, 195, 165, 197,
  163, 195, 174, 195, 182, 195, 177, 195, 165, 196, 188, 195, 174, 197,
  190, 195, 165, 197, 163, 195, 174, 225, 187, 157, 195, 177];

final decodedBytes = utf8Decoder.convert(encodedBytes);
print(decodedBytes); // Îñţérñåţîöñåļîžåţîờñ
```

如果已编码的输入包含无效的 UTF-8 字节序列，且 [allowMalformed] 为 `false`（默认值），则抛出 [FormatException]。

如果 [allowMalformed] 为 `true`，无效字节序列会被转换为一个或多个 Unicode 替换字符 U+FFFD（'�'）。

将 `allowMalformed` 设置为 true 的示例：

```dart
const utf8Decoder = Utf8Decoder(allowMalformed: true);
const encodedBytes = [0xFF];
final decodedBytes = utf8Decoder.convert(encodedBytes);
print(decodedBytes); // �
```

## 构造函数

### new

```dart
const Utf8Decoder({bool _allowMalformed = false})
```

实例化一个新的 [Utf8Decoder]。

可选参数 [_allowMalformed] 定义了 [convert] 处理无效或未终止字符序列的方式。

如果为 `true`，[convert] 会将无效（或未终止）的字符序列替换为 Unicode 替换字符 `U+FFFD`（�）；否则会抛出 [FormatException]。

## 实例方法

### convert

```dart
String convert(List<int> codeUnits, [int start = 0, int? end])
```

将 UTF-8 码元（[codeUnits]，一个由无符号 8 位整数组成的列表）转换为对应的字符串。

使用从 [start] 到 [end]（不含 end）的码元。如果省略 [end]，默认为 `codeUnits.length`。

如果 [codeUnits] 以 [unicodeBomCharacterRune] 的编码开头，则该字符会被丢弃。

### startChunkedConversion

```dart
ByteConversionSink startChunkedConversion(Sink<String> sink)
```

开始一次分块转换。

如果给定的 [sink] 是 [StringConversionSink]，转换器的工作效率会更高。
