---
title: RawSynchronousSocket
slug: RawSynchronousSocket-class
---

一个用于通过 TCP 套接字进行同步通信的低级类。

警告：[RawSynchronousSocket] 大概应该只用于连接到 "localhost"。下面这些操作会阻塞调用线程以等待网络响应。在这些操作完成之前，该线程无法处理任何其他事件。[RawSynchronousSocket] 不适用于对性能要求较高或需要异步 I/O 的应用（如服务器）。这类应用应改用 [Socket] 或 [RawSocket] 类中提供的非阻塞套接字和异步操作。

## 静态方法

### connectSync

```dart
RawSynchronousSocket connectSync(host, int port)
```

创建一个新的套接字连接并返回一个 [RawSynchronousSocket]。

[host] 可以是 [String] 或 [InternetAddress]。如果 [host] 是 [String]，[connectSync] 会执行一次 [InternetAddress.lookup]，并依次尝试返回的所有 [InternetAddress]，直到连接成功为止。如果始终未能建立连接，则返回第一次连接失败时的错误。

## 实例属性

### address

no setter
用于连接此套接字的 [InternetAddress]。

### port

no setter
此套接字使用的端口。

### remoteAddress

no setter
此套接字所连接的远程 [InternetAddress]。

### remotePort

no setter
此套接字所连接的远程端口。

## 实例方法

### available

```dart
int available()
```

套接字中已接收但尚未读取、可供读取的字节数。

### closeSync

```dart
void closeSync()
```

关闭 [RawSynchronousSocket]。

调用 [closeSync] 之后，再尝试调用 [readSync]、[readIntoSync]、[writeFromSync]、[remoteAddress] 和 [remotePort] 将导致抛出 [SocketException]。

### readIntoSync

```dart
int readIntoSync(List<int> buffer, [int start = 0, int? end])
```

将字节读入一个已有的 [buffer] 中。

读取字节并将其写入 [buffer] 中从 [start] 到 [end] 的范围内。[start] 必须非负且不大于 [buffer].length。如果省略 [end]，则默认为 [buffer].length；否则 [end] 必须不小于 [start] 且不大于 [buffer].length。

返回实际读取的字节数。如果文件中没有足够的字节可读，该数量可能小于 `end - start`。

### readSync

```dart
List<int>? readSync(int bytes)
```

从套接字中最多读取 [bytes] 个字节。

阻塞并等待套接字发送的、最多指定字节数的响应。[bytes] 指定要读取的最大字节数。返回读取到的字节列表，其长度可能小于 [bytes] 指定的值。

### shutdown

```dart
void shutdown(SocketDirection direction)
```

在指定方向上关闭套接字。

调用 shutdown 不会抛出异常，且支持多次调用。如果 [SocketDirection.receive] 和 [SocketDirection.send] 两个方向都已关闭，套接字就会被完全关闭，效果等同于调用了 [closeSync]。

### writeFromSync

```dart
void writeFromSync(List<int> buffer, [int start = 0, int? end])
```

将 [buffer] 中的内容写入套接字。

会读取从索引 [start] 到索引 [end] 的缓冲区内容。[start] 必须非负且不大于 [buffer].length。如果省略 [end]，则默认为 [buffer].length；否则 [end] 必须不小于 [start] 且不大于 [buffer].length。
