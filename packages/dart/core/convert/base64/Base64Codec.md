---
title: Base64Codec
slug: Base64Codec-class
---

A [base64](https://tools.ietf.org/html/rfc4648) encoder and decoder.

A [Base64Codec] allows base64 encoding bytes into ASCII strings and decoding valid encodings back to bytes.

This implementation only handles the simplest RFC 4648 base64 and base64url encodings. It does not allow invalid characters when decoding and it requires, and generates, padding so that the input is always a multiple of four characters.

## 实例方法

### decode

```dart
Uint8List decode(String encoded)
```

Decodes [encoded].

The input is decoded as if by `decoder.convert`.

The returned [Uint8List] contains exactly the decoded bytes, so the [Uint8List.length] is precisely the number of decoded bytes. The [Uint8List.buffer] may be larger than the decoded bytes.

### normalize

```dart
String normalize(String source, [int start = 0, int? end])
```

Validates and normalizes the base64 encoded data in [source].

Only acts on the substring from [start] to [end], with [end] defaulting to the end of the string.

Normalization will:
- Unescape any `%`-escapes.
- Only allow valid characters (`A`-`Z`, `a`-`z`, `0`-`9`, `/` and `+`).
- Normalize a `_` or `-` character to `/` or `+`.
- Validate that existing padding (trailing `=` characters) is correct.
- If no padding exists, add correct padding if necessary and possible.
- Validate that the length is correct (a multiple of four).

