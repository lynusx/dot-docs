---
title: RawSocket
slug: RawSocket-class
---

一个 TCP 连接。

一个 _套接字连接_ 将一个 _本地_ 套接字连接到一个 _远程_ 套接字。本地套接字接收到的数据以 [Uint8List] 形式呈现，通过 [read] 方法获取，并可通过 [write] 方法发送给远程套接字。

此类的 [Stream] 接口提供有关某种变化何时发生的事件通知，例如数据已可用（[RawSocketEvent.read]）或远端已停止监听（[RawSocketEvent.closed]）。

## 静态方法

### connect

```dart
Future<RawSocket> connect(
  host,
  int port, {
  sourceAddress,
  int sourcePort = 0,
  Duration? timeout,
})
```

创建一个到指定主机和端口的新套接字连接。

返回一个 [Future]：连接成功后以 [RawSocket] 完成，如果主机查询或连接失败则以错误完成。

[host] 可以是 [String] 或 [InternetAddress]。如果 [host] 是 [String]，[connect] 会执行一次 [InternetAddress.lookup]，并依次尝试返回的所有 [InternetAddress]，直到连接成功为止。如果 IPv4 和 IPv6 地址都可用，则优先通过 IPv4 建立连接。如果始终无法建立连接，则返回第一次连接失败时的错误。

参数 [sourceAddress] 可用于指定建立连接时要绑定的本地地址。[sourceAddress] 可以是 [String] 或 [InternetAddress]。如果传入的是 [String]，它必须是一个数字形式的 IP 地址。

[sourcePort] 定义要绑定的本地端口。如果未指定 [sourcePort] 或其值为 0，则会自动选择一个端口。

参数 [timeout] 用于指定等待建立连接的最长允许时间。如果 [timeout] 超过系统级别的超时时长，超时可能会比 [timeout] 指定的时间更早发生。超时后会抛出 [SocketException]，并取消所有正在进行的、针对 [host] 的连接尝试。

### startConnect

```dart
Future<ConnectionTask<RawSocket>> startConnect(
  host,
  int port, {
  sourceAddress,
  int sourcePort = 0,
})
```

类似 [connect]，但返回一个以 [ConnectionTask] 完成的 [Future]；如果不再需要该 [RawSocket]，可以取消该任务。

## 实例属性

### address

no setter
用于连接此套接字的 [InternetAddress]。

如果套接字已关闭，则抛出 [SocketException]。

### port

no setter
此套接字使用的端口。

如果套接字已关闭，则抛出 [SocketException]。

### readEventsEnabled

设置或获取 [RawSocket] 是否应监听 [RawSocketEvent.read] 和 [RawSocketEvent.readClosed] 事件。默认值为 `true`。

警告：如果 [SocketDirection.receive] 和 [SocketDirection.send] 方向被分别独立关闭，将 [readEventsEnabled] 设为 `false` 可能会导致套接字无法完全关闭。详见 [shutdown]。

### remoteAddress

no setter
此套接字所连接的远程 [InternetAddress]。

如果套接字已关闭，则抛出 [SocketException]。

### remotePort

no setter
此套接字所连接的远程端口。

如果套接字已关闭，则抛出 [SocketException]。

### writeEventsEnabled

设置或获取 [RawSocket] 是否应监听 [RawSocketEvent.write] 事件。默认值为 `true`。这是一个一次性监听器，必须再次将 writeEventsEnabled 设为 true 才能接收下一次写事件。

## 实例方法

### available

```dart
int available()
```

套接字中已接收但尚未读取、可供读取的字节数。

### close

```dart
Future<RawSocket> close()
```

关闭套接字。

返回一个 future，在底层连接被完全销毁后以此套接字完成。

调用 [close] 永远不会抛出异常，且支持多次调用。调用 [close] 可能会触发一个 [RawSocketEvent.readClosed] 事件。

### getRawOption

```dart
Uint8List getRawOption(RawSocketOption option)
```

读取有关 [RawSocket] 的底层信息。

可用选项参见 [RawSocketOption]。

成功时返回 [RawSocketOption.value]。

失败时抛出 [OSError]。

### read

```dart
Uint8List? read([int? len])
```

从套接字中最多读取 [len] 个字节。

此函数是非阻塞的，只有在有数据可用时才会返回数据。如果可立即读取的字节数少于 [len]，则实际读取的字节数会更少。如果没有可用数据，则返回 `null`。

### readMessage

```dart
SocketMessage? readMessage([int? count])
```

从套接字中读取一条最多包含 [count] 个字节的消息。

此函数与 [read] 的区别在于，它还会返回已发送的任何 [SocketControlMessage]。

此函数是非阻塞的，只有在有数据可用时才会返回数据。如果可立即读取的字节数少于 [count]，则实际读取的字节数会更少。[SocketMessage] 中数据缓冲区的长度即表示实际读取的字节数。

如果没有可用数据，则返回 `null`。

[RawSecureSocket] 不支持此方法。

在 Android、Fuchsia、Windows 上不受支持。

### sendMessage

```dart
int sendMessage(
  List<SocketControlMessage> controlMessages,
  List<int> data, [
  int offset = 0,
  int? count,
])
```

向套接字写入套接字控制消息和数据字节。

将 [controlMessages] 以及从 [offset] 开始、最多 [count] 个字节的 [data] 写入套接字。如果未提供 [count]，则会尽可能多地写入字节。如果不需要发送控制消息，请改用 [write]。

发送的控制消息被接收后会一直保留，直到下一次调用 [readMessage]，届时所有当前可用的控制消息都会作为返回的 [SocketMessage] 的一部分提供。调用 [read] 只会读取数据字节，不会影响控制消息。

[count] 必须为正数（大于零）。

返回实际写入的字节数，该值不会大于 [count]，也不会大于 `data.length - offset`。返回值为零表示控制消息未被发送。

此函数是非阻塞的，只有在套接字中有可用缓冲区空间时才会写入数据。

如果消息发送失败，则抛出 [OSError]。

[RawSecureSocket] 不支持此方法。

在 Android、Fuchsia、Windows 上不受支持。

### setOption

```dart
bool setOption(SocketOption option, bool enabled)
```

自定义 [RawSocket] 的行为。

可用选项参见 [SocketOption]。

如果选项设置成功则返回 `true`，否则返回 `false`。

### setRawOption

```dart
void setRawOption(RawSocketOption option)
```

自定义 [RawSocket] 的行为。

可用选项参见 [RawSocketOption]。

失败时抛出 [OSError]。

### shutdown

```dart
void shutdown(SocketDirection direction)
```

在 [direction] 方向上关闭套接字。

调用 [shutdown] 永远不会抛出异常，且支持多次调用。使用 [SocketDirection.both] 或 [SocketDirection.receive] 调用 shutdown 可能会触发一个 [RawSocketEvent.readClosed] 事件。

警告：只有在所有可用数据都被排空且已派发 [RawSocketEvent.readClosed] 之后，[SocketDirection.receive] 方向才被视为已完全关闭。如果在不排空数据的情况下分别关闭 [SocketDirection.receive] 和 [SocketDirection.send] 方向，套接字会一直保留，直到数据被排空为止。当 [readEventsEnabled] 被设为 `false`，或接收到的数据没有在响应这些事件时被 [read] 时，就可能出现这种情况。同时使用 [SocketDirection.both] 关闭两个方向则不受此限制，此时会直接丢弃所有已接收的数据。

### write

```dart
int write(List<int> buffer, [int offset = 0, int? count])
```

将缓冲区从 [offset] 偏移量开始的最多 [count] 个字节写入套接字。

返回成功写入的字节数。此函数是非阻塞的，只有在套接字中有可用缓冲区空间时才会写入数据，这意味着实际成功写入的字节数可能小于 `count`，甚至可能为 0。

除非通过 [RawSocket.setOption] 设置了 [SocketOption.tcpNoDelay]，否则缓冲区的传输可能会被延迟。

[offset] 的默认值为 0，[count] 的默认值为 `buffer.length - offset`。
