---
title: UriData
slug: UriData-class
---

A way to access the structure of a `data:` URI.

Data URIs are non-hierarchical URIs that can contain any binary data. They are defined by [RFC 2397](https://tools.ietf.org/html/rfc2397).

This class allows parsing the URI text, extracting individual parts of the URI, as well as building the URI text from structured parts.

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

Creates a `data:` URI containing an encoding of [bytes].

Equivalent to `Uri.dataFromBytes(...).data`, but may be more efficient if the [uri] itself isn't used.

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

Creates a `data:` URI containing the [content] string.

Equivalent to `Uri.dataFromString(...).data`, but may be more efficient if the [uri] itself isn't used.

### fromUri

```dart
UriData.fromUri(Uri uri)
```

Creates a `DataUri` from a [Uri] which must have `data` as [Uri.scheme].

The [uri] must have scheme `data` and no authority or fragment, and the path (concatenated with the query, if there is one) must be valid as data URI content with the same rules as [parse].

## 静态方法

### parse

```dart
UriData parse(String uri)
```

Parses a string as a `data` URI.

The string must have the format:

```plaintext
'data:' (type '/' subtype)? (';' attribute '=' value)* (';base64')? ',' data
````

where `type`, `subtype`, `attribute` and `value` are specified in RFC-2045, and `data` is a sequence of URI-characters (RFC-2396 `uric`).

This means that all the characters must be ASCII, but the URI may contain percent-escapes for non-ASCII byte values that need an interpretation to be converted to the corresponding string.

Parsing checks that Base64 encoded data is valid, and it normalizes it to use the default Base64 alphabet and to use padding. Non-Base64 data is escaped using percent-escapes as necessary to make it valid, and existing escapes are case normalized.

Accessing the individual parts may fail later if they turn out to have content that cannot be decoded successfully as a string, for example if existing percent escapes represent bytes that cannot be decoded by the chosen [Encoding] (see [contentAsString]).

A [FormatException] is thrown if [uri] is not a valid data URI.

## 实例属性

### charset
no setter
The charset parameter of the media type.

If the parameters of the media type contains a `charset` parameter then this returns its value, otherwise it returns `US-ASCII`, which is the default charset for data URIs. If the values contain non-ASCII percent escapes, they are decoded as UTF-8.

If the MIME type representation in the URI text contains URI escapes, they are unescaped in the returned string.

### contentText
no setter
The content part of the data URI, as its actual representation.

This string may contain percent escapes.

### isBase64
no setter
Whether the data is Base64 encoded or not.

### mimeType
no setter
The MIME type of the data URI.

A data URI consists of a "media type" followed by data. The media type starts with a MIME type and can be followed by extra parameters. If the MIME type representation in the URI text contains URI escapes, they are unescaped in the returned string. If the value contain non-ASCII percent escapes, they are decoded as UTF-8.

Example:
```
data:text/plain;charset=utf-8,Hello%20World!
```
This data URI has the media type `text/plain;charset=utf-8`, which is the MIME type `text/plain` with the parameter `charset` with value `utf-8`. See [RFC 2045](https://tools.ietf.org/html/rfc2045) for more detail.

If the first part of the data URI is empty, it defaults to `text/plain`.

### parameters
no setter
A map representing the parameters of the media type.

A data URI may contain parameters between the MIME type and the data. This converts these parameters to a map from parameter name to parameter value. The map only contains parameters that actually occur in the URI. The `charset` parameter has a default value even if it doesn't occur in the URI, which is reflected by the [charset] getter. This means that [charset] may return a value even if `parameters["charset"]` is `null`.

If the values contain non-ASCII values or percent escapes, they are decoded as UTF-8.

### uri
no setter
The [Uri] that this `UriData` is giving access to.

Returns a `Uri` with scheme `data` and the remainder of the data URI as path.

## 实例方法

### contentAsBytes

```dart
Uint8List contentAsBytes()
```

The content part of the data URI as bytes.

If the data is Base64 encoded, it will be decoded to bytes.

If the data is not Base64 encoded, it will be decoded by unescaping percent-escaped characters and returning byte values of each unescaped character. The bytes will not be, e.g., UTF-8 decoded.

### contentAsString

```dart
String contentAsString({Encoding? encoding})
```

Creates a string from the content of the data URI.

If the content is Base64 encoded, it will be decoded to bytes and then decoded to a string using [encoding]. If encoding is omitted, the value of a `charset` parameter is used if it is recognized by [Encoding.getByName]; otherwise it defaults to the [ascii] encoding, which is the default encoding for data URIs that do not specify an encoding.

If the content is not Base64 encoded, it will first have percent-escapes converted to bytes and then the character codes and byte values are decoded using [encoding].

### isCharset

```dart
bool isCharset(String charset)
```

Checks whether the charset parameter of the mime type is [charset].

If this URI has no "charset" parameter, it is assumed to have a default of `charset=US-ASCII`. If [charset] is empty, it's treated like `"US-ASCII"`.

Returns true if [charset] and the "charset" parameter value are equal strings, ignoring the case of ASCII letters, or both correspond to the same [Encoding], as given by [Encoding.getByName].

### isEncoding

```dart
bool isEncoding(Encoding encoding)
```

Whether the charset parameter represents [encoding].

If the "charset" parameter is not present in the URI, it defaults to "US-ASCII", which is the [ascii] encoding. If present, it's converted to an [Encoding] using [Encoding.getByName], and compared to [encoding].

### isMimeType

```dart
bool isMimeType(String mimeType)
```

Whether the [UriData.mimeType] is equal to [mimeType].

Compares the `data:` URI's MIME type to [mimeType] with a case- insensitive comparison which ignores the case of ASCII letters.

An empty [mimeType] is considered equivalent to `text/plain`, both in the [mimeType] argument and in the `data:` URI itself.

