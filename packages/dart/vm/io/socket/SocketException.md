---
title: SocketException
slug: SocketException-class
---

Exception thrown when a socket operation fails.

## 构造函数

### new

```dart
const SocketException(
  String message, {
  OSError? osError,
  InternetAddress? address,
  int? port,
})
```

Creates a [SocketException] with the provided values.

### closed

```dart
const SocketException.closed()
```

Creates an exception reporting that a socket was used after it was closed.

## 实例属性

### address

The address of the socket giving rise to the exception.

This is either the source or destination address of a socket, or it can be `null` if no socket end-point was involved in the cause of the exception.

### message

Description of the error.

### osError

The underlying OS error.

If this exception is not thrown due to an OS error, the value is `null`.

### port

The port of the socket giving rise to the exception.

This is either the source or destination address of a socket, or it can be `null` if no socket end-point was involved in the cause of the exception.
