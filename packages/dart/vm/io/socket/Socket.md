---
title: Socket
slug: Socket-class
---

两个套接字之间的 TCP 连接。

一个 _套接字连接_ 将一个 _本地_ 套接字连接到一个 _远程_ 套接字。本地套接字接收到的数据以 [Uint8List] 形式呈现，通过此类的 [Stream] 接口提供，并可通过此类的 [IOSink] 接口发送给远程套接字。

除非通过 [Socket.setOption] 设置了 [SocketOption.tcpNoDelay]，否则通过 [IOSink] 接口发送的数据传输可能会被延迟。

## 静态方法

### connect

```dart
Future<Socket> connect(
  host,
  int port, {
  sourceAddress,
  int sourcePort = 0,
  Duration? timeout,
})
```

创建一个到指定主机和端口的新套接字连接，并返回一个 [Future]：连接成功后以 [Socket] 完成，如果主机查询或连接失败则以错误完成。

[host] 可以是 [String] 或 [InternetAddress]。如果 [host] 是 [String]，[connect] 会执行一次 [InternetAddress.lookup]，并依次尝试返回的所有 [InternetAddress]，直到连接成功为止。如果始终未能建立连接，则返回第一次连接失败时的错误。

参数 [sourceAddress] 可用于指定建立连接时要绑定的本地地址。[sourceAddress] 可以是 [String] 或 [InternetAddress]。如果传入的是 [String]，它必须是一个数字形式的 IP 地址。

[sourcePort] 定义要绑定的本地端口。如果未指定 [sourcePort] 或其值为 0，则会自动选择一个端口。

参数 [timeout] 用于指定等待建立连接的最长允许时间。如果 [timeout] 超过系统级别的超时时长，超时可能会比 [timeout] 指定的时间更早发生。超时后会抛出 [SocketException]，并取消所有正在进行的、针对 [host] 的连接尝试。

### startConnect

```dart
Future<ConnectionTask<Socket>> startConnect(
  host,
  int port, {
  sourceAddress,
  int sourcePort = 0,
})
```

类似 [connect]，但返回一个以 [ConnectionTask] 完成的 [Future]；如果不再需要该 [Socket]，可以取消该任务。

## 实例属性

### address

no setter
用于连接此套接字的 [InternetAddress]。

如果套接字已关闭，则抛出 [SocketException]。

### port

no setter
此套接字使用的端口。

如果套接字已关闭，则抛出 [SocketException]。如果此套接字是 Unix 域套接字，端口为 0。

### remoteAddress

no setter
此套接字所连接的远程 [InternetAddress]。

如果套接字已关闭，则抛出 [SocketException]。

### remotePort

no setter
此套接字所连接的远程端口。

如果套接字已关闭，则抛出 [SocketException]。如果此套接字是 Unix 域套接字，端口为 0。

## 实例方法

### addError

```dart
void addError(Object error, [StackTrace? stackTrace])
```

在套接字上不支持的操作。

此方法继承自 [IOSink]，在套接字上不受支持，**不得**调用。套接字没有报告错误的方式，因此通过 [addError] 传给套接字的任何错误都会丢失。

### destroy

```dart
void destroy()
```

双向销毁该套接字。

调用 [destroy] 会在流上发送一个关闭事件，此后套接字将不再对通过管道传入的数据作出反应。

如果只想关闭 [Socket] 的发送端，请调用（继承自 [IOSink] 的）[close]。

### getRawOption

```dart
Uint8List getRawOption(RawSocketOption option)
```

读取有关 [RawSocket] 的底层信息。

可用选项参见 [RawSocketOption]。

成功时返回 [RawSocketOption.value]。

失败时抛出 [OSError]；如果套接字已被销毁或已升级为安全套接字，则抛出 [SocketException]。

### setOption

```dart
bool setOption(SocketOption option, bool enabled)
```

自定义 [RawSocket] 的行为。

可用选项参见 [SocketOption]。

如果选项设置成功则返回 `true`，否则返回 `false`。

如果套接字已被销毁或已升级为安全套接字，则抛出 [SocketException]。

### setRawOption

```dart
void setRawOption(RawSocketOption option)
```

自定义 [RawSocket] 的行为。

可用选项参见 [RawSocketOption]。

失败时抛出 [OSError]；如果套接字已被销毁或已升级为安全套接字，则抛出 [SocketException]。
