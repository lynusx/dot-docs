---
title: UriData
slug: UriData-class
---

用于访问 `data:` URI 结构的一种方式。

数据 URI（data URI）是可包含任意二进制数据的非层次化 URI，由 [RFC 2397](https://tools.ietf.org/html/rfc2397) 定义。

此类支持解析 URI 文本、提取 URI 的各个组成部分，以及从结构化的各部分构建 URI 文本。

## 构造函数

### fromBytes

```dart
UriData.fromBytes(
  List<int> bytes, {
  String mimeType = "application/octet-stream",
  Map<String, String>? parameters,
  bool percentEncoded = false,
})
```

创建一个包含 [bytes] 编码的 `data:` URI。

等价于 `Uri.dataFromBytes(...).data`，但如果不需要用到 [uri] 本身，可能会更高效。

### fromString

```dart
UriData.fromString(
  String content, {
  String? mimeType,
  Encoding? encoding,
  Map<String, String>? parameters,
  bool base64 = false,
})
```

创建一个包含 [content] 字符串的 `data:` URI。

等价于 `Uri.dataFromString(...).data`，但如果不需要用到 [uri] 本身，可能会更高效。

### fromUri

```dart
UriData.fromUri(Uri uri)
```

从 [Uri] 创建一个 `DataUri`，该 [Uri] 的 [Uri.scheme] 必须为 `data`。

[uri] 必须以 `data` 为方案（scheme），不含权限（authority）或片段（fragment），且其路径（如果存在查询部分，则为路径与查询拼接后的结果）必须是符合 [parse] 同一套规则的有效数据 URI 内容。

## 静态方法

### parse

```dart
UriData parse(String uri)
```

将字符串解析为 `data` URI。

该字符串必须符合以下格式：

```plaintext
'data:' (type '/' subtype)? (';' attribute '=' value)* (';base64')? ',' data
```

其中 `type`、`subtype`、`attribute` 和 `value` 由 RFC-2045 规定，`data` 是一串 URI 字符（RFC-2396 中的 `uric`）。

这意味着所有字符都必须是 ASCII 字符，但 URI 中可以包含百分号转义（percent-escape），用于表示需要经过解释才能转换为对应字符串的非 ASCII 字节值。

解析过程会检查 Base64 编码的数据是否有效，并将其规范化为使用默认的 Base64 字母表并带填充；非 Base64 数据会在必要时使用百分号转义进行转义以使其有效，已有的转义序列也会被规范化为统一大小写。

如果访问各个部分时发现其内容无法成功解码为字符串，后续访问可能失败，例如现有的百分号转义所表示的字节无法用所选的 [Encoding] 解码（参见 [contentAsString]）。

如果 [uri] 不是有效的数据 URI，将抛出 [FormatException]。

## 实例属性

### charset

no setter
媒体类型（media type）的 charset 参数。

如果媒体类型的参数中包含 `charset` 参数，则返回其值；否则返回 `US-ASCII`，这是数据 URI 的默认字符集。如果值中包含非 ASCII 的百分号转义，会按 UTF-8 解码。

如果 URI 文本中的 MIME 类型表示包含 URI 转义，会在返回的字符串中被反转义。

### contentText

no setter
数据 URI 的内容部分，以其实际表示形式给出。

该字符串可能包含百分号转义。

### isBase64

no setter
该数据是否为 Base64 编码。

### mimeType

no setter
数据 URI 的 MIME 类型。

数据 URI 由一个"媒体类型"后跟数据组成。媒体类型以 MIME 类型开头，之后可以跟额外的参数。如果 URI 文本中的 MIME 类型表示包含 URI 转义，会在返回的字符串中被反转义；如果值中包含非 ASCII 的百分号转义，会按 UTF-8 解码。

示例：

```
data:text/plain;charset=utf-8,Hello%20World!
```

此数据 URI 的媒体类型为 `text/plain;charset=utf-8`，即 MIME 类型 `text/plain` 附带值为 `utf-8` 的 `charset` 参数。更多细节参见 [RFC 2045](https://tools.ietf.org/html/rfc2045)。

如果数据 URI 的第一部分为空，默认使用 `text/plain`。

### parameters

no setter
表示媒体类型参数的映射。

数据 URI 可以在 MIME 类型与数据之间包含参数，该属性将这些参数转换为从参数名到参数值的映射。此映射只包含 URI 中实际出现的参数。即使 URI 中未出现 `charset` 参数，它也有一个默认值，该默认值反映在 [charset] 获取器中。这意味着即使 `parameters["charset"]` 为 `null`，[charset] 仍可能返回一个值。

如果值中包含非 ASCII 值或百分号转义，会按 UTF-8 解码。

### uri

no setter
此 `UriData` 所提供访问的 [Uri]。

返回一个方案为 `data`、路径为数据 URI 剩余部分的 `Uri`。

## 实例方法

### contentAsBytes

```dart
Uint8List contentAsBytes()
```

以字节形式返回数据 URI 的内容部分。

如果数据为 Base64 编码，将被解码为字节。

如果数据不是 Base64 编码，将通过反转义百分号转义字符并返回每个反转义字符的字节值来解码。这些字节不会再经过例如 UTF-8 之类的解码。

### contentAsString

```dart
String contentAsString({Encoding? encoding})
```

根据数据 URI 的内容创建一个字符串。

如果内容为 Base64 编码，会先解码为字节，再使用 [encoding] 解码为字符串。如果省略 encoding，则在 `charset` 参数能被 [Encoding.getByName] 识别时使用该参数的值；否则默认使用 [ascii] 编码，这是未指定编码的数据 URI 的默认编码。

如果内容不是 Base64 编码，会先将百分号转义转换为字节，再使用 [encoding] 解码这些字符编码和字节值。

### isCharset

```dart
bool isCharset(String charset)
```

检查该 MIME 类型的 charset 参数是否为 [charset]。

如果此 URI 没有 "charset" 参数，则视为默认具有 `charset=US-ASCII`。如果 [charset] 为空，则按 `"US-ASCII"` 处理。

如果 [charset] 与 "charset" 参数值在忽略 ASCII 字母大小写的情况下是相等的字符串，或者二者按 [Encoding.getByName] 对应同一个 [Encoding]，则返回 true。

### isEncoding

```dart
bool isEncoding(Encoding encoding)
```

charset 参数是否表示 [encoding]。

如果 URI 中不存在 "charset" 参数，默认值为 "US-ASCII"，即 [ascii] 编码。如果存在，会通过 [Encoding.getByName] 转换为 [Encoding]，再与 [encoding] 比较。

### isMimeType

```dart
bool isMimeType(String mimeType)
```

[UriData.mimeType] 是否等于 [mimeType]。

将 `data:` URI 的 MIME 类型与 [mimeType] 进行比较，比较时忽略 ASCII 字母的大小写。

空的 [mimeType]（无论是作为 [mimeType] 参数还是在 `data:` URI 本身中）视为等价于 `text/plain`。
