---
title: MethodCodec
slug: MethodCodec-class
---

A codec for method calls and enveloped results.

All operations throw an exception, if conversion fails.

See also:

- [MethodChannel], which use [MethodCodec]s for communication between Flutter and platform plugins.
- [EventChannel], which use [MethodCodec]s for communication between Flutter and platform plugins.

## 实例方法

### decodeEnvelope

```dart
dynamic decodeEnvelope(ByteData envelope)
```

Decodes the specified result [envelope] from binary.

Throws [PlatformException], if [envelope] represents an error, otherwise returns the enveloped result.

The type returned from [decodeEnvelope] is `dynamic` (not `Object?`), which means *no type checking is performed on its return value*. It is strongly recommended that the return value be immediately cast to a known type to prevent runtime errors due to typos that the type checker could otherwise catch.

### decodeMethodCall

```dart
MethodCall decodeMethodCall(ByteData? methodCall)
```

Decodes the specified [methodCall] from binary.

### encodeErrorEnvelope

```dart
ByteData encodeErrorEnvelope({
  required String code,
  String? message,
  Object? details,
})
```

Encodes an error result into a binary envelope.

The specified error [code], human-readable error [message] and error [details] correspond to the fields of [PlatformException].

### encodeMethodCall

```dart
ByteData encodeMethodCall(MethodCall methodCall)
```

Encodes the specified [methodCall] into binary.

### encodeSuccessEnvelope

```dart
ByteData encodeSuccessEnvelope(Object? result)
```

Encodes a successful [result] into a binary envelope.

