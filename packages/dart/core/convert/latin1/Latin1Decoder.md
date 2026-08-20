---
title: Latin1Decoder
slug: Latin1Decoder-class
---

此类用于将 Latin-1 字节（由无符号 8 位整数组成的列表）转换为字符串。

示例：

```dart
final latin1Decoder = latin1.decoder;

const encodedBytes = [224, 225, 226, 227, 228, 229];
final decoded = latin1Decoder.convert(encodedBytes);
print(decoded); // àáâãäå

// 以十六进制值作为源数据
const hexBytes = [0xe0, 0xe1, 0xe2, 0xe3, 0xe4, 0xe5];
final decodedHexBytes = latin1Decoder.convert(hexBytes);
print(decodedHexBytes); // àáâãäå
```

如果已编码的输入包含不在 0 到 255 范围内的值，且 [allowInvalid] 为 false（默认值），则抛出 [FormatException]。

如果 [allowInvalid] 为 true，无效字节会被转换为 Unicode 替换字符 U+FFFD（�）。

将 `allowInvalid` 设置为 true 的示例：

```dart
const latin1Decoder = Latin1Decoder(allowInvalid: true);
const encodedBytes = [300];
final decoded = latin1Decoder.convert(encodedBytes);
print(decoded); // �
```

## 构造函数

### new

```dart
const Latin1Decoder({bool allowInvalid = false})
```

实例化一个新的 [Latin1Decoder]。

可选参数 [allowInvalid] 定义了 [convert] 处理无效字节的方式。

如果为 `true`，[convert] 会将无效字节替换为 Unicode 替换字符 `U+FFFD`（�）；否则会抛出 [FormatException]。

## 实例方法

### startChunkedConversion

```dart
ByteConversionSink startChunkedConversion(Sink<String> sink)
```

开始一次分块转换。

如果给定的 [sink] 是 [StringConversionSink]，转换器的工作效率会更高。
