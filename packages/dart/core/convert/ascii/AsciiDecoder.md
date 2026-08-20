---
title: AsciiDecoder
slug: AsciiDecoder-class
---

将 ASCII 字节转换为字符串。

示例：

```dart
const asciiDecoder = AsciiDecoder();
final asciiValues = [68, 97, 114, 116];
final result = asciiDecoder.convert(asciiValues);
print(result); // Dart
```

如果 [bytes] 包含不在 0 到 127 范围内的值，且 [allowInvalid] 为 `false`（默认值），则抛出 [FormatException]。

如果 [allowInvalid] 为 `true`，则任何超出 0 到 127 范围的字节都会被替换为 Unicode 替换字符 U+FFFD（'�'）。

将 `allowInvalid` 设置为 true 的示例：

```dart
const asciiDecoder = AsciiDecoder(allowInvalid: true);
final asciiValues = [68, 97, 114, 116, 20, 0xFF];
final result = asciiDecoder.convert(asciiValues);
print(result); // Dart �
print(result.codeUnits.last.toRadixString(16)); // fffd
```

## 实例方法

### startChunkedConversion

```dart
ByteConversionSink startChunkedConversion(Sink<String> sink)
```

开始一次分块转换。

如果给定的 [sink] 是 [StringConversionSink]，转换器的工作效率会更高。
