---
title: Base64Decoder
slug: Base64Decoder-class
---

Decoder for base64 encoded data.

This decoder accepts both base64 and base64url ("url-safe") encodings.

The encoding is required to be properly padded.

Throws a [FormatException] if the input is not valid base64 data.

Example:
```dart
final base64Decoder = base64.decoder;
const base64Bytes = 'RGFydCBpcyBvcGVuIHNvdXJjZQ==';
final decodedBytes = base64Decoder.convert(base64Bytes);
// decodedBytes: [68, 97, 114, 116, 32, 105, 115, 32, 111, 112, 101, 110,
// 32, 115, 111, 117, 114, 99, 101]

// Print as string using UTF-8 decoder
print(utf8.decode(decodedBytes)); // Dart is open source
```

## 实例方法

### convert

```dart
Uint8List convert(String input, [int start = 0, int? end])
```

Decodes the characters of [input] from [start] to [end] as base64.

If [start] is omitted, it defaults to the start of [input]. If [end] is omitted, it defaults to the end of [input].

The returned [Uint8List] contains exactly the decoded bytes, so the [Uint8List.length] is precisely the number of decoded bytes. The [Uint8List.buffer] may be larger than the decoded bytes.

