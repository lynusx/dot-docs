---
title: SocketException
slug: SocketException-class
---

当套接字操作失败时抛出的异常。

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

使用提供的值创建一个 [SocketException]。

### closed

```dart
const SocketException.closed()
```

创建一个异常，报告套接字在关闭后仍被使用。

## 实例属性

### address

导致此异常的套接字地址。

这是套接字的源地址或目标地址；如果异常的起因未涉及任何套接字端点，则可以为 `null`。

### message

错误描述。

### osError

底层操作系统错误。

如果此异常不是由操作系统错误引发的，则该值为 `null`。

### port

导致此异常的套接字端口。

这是套接字的源地址或目标地址；如果异常的起因未涉及任何套接字端点，则可以为 `null`。
