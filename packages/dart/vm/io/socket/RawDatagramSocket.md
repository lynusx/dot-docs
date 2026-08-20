---
title: RawDatagramSocket
slug: RawDatagramSocket-class
---

UDP 套接字的无缓冲接口。

原始数据报套接字以底层操作系统接收数据的相同分块方式，交付一个 [RawSocketEvent] 的 [Stream]。

请注意，由于远程对端无法关闭 UDP 套接字，因此永远不会收到 [RawSocketEvent.readClosed] 事件。

它与 [POSIX 原始套接字](http://man7.org/linux/man-pages/man7/raw.7.html) 并不相同。

```dart
import 'dart:io';
import 'dart:typed_data';

void main() async {
  // 从 NTP 服务器读取当前时间。
  final serverAddress = (await InternetAddress.lookup('pool.ntp.org')).first;
  final clientSocket = await RawDatagramSocket.bind(
      serverAddress.type == InternetAddressType.IPv6
          ? InternetAddress.anyIPv6
          : InternetAddress.anyIPv4,
      0);
  final ntpQuery = Uint8List(48);
  ntpQuery[0] = 0x23; // 参见 RFC 5905 7.3

  clientSocket.listen((event) {
    switch (event) {
      case RawSocketEvent.read:
        final datagram = clientSocket.receive();
        // 解析 `datagram.data`
        clientSocket.close();
        break;
      case RawSocketEvent.write:
        if (clientSocket.send(ntpQuery, serverAddress, 123) > 0) {
          clientSocket.writeEventsEnabled = false;
        }
        break;
      case RawSocketEvent.closed:
        break;
      default:
        throw "Unexpected event $event";
    }
  });
}
```

## 静态方法

### bind

```dart
Future<RawDatagramSocket> bind(
  host,
  int port, {
  bool reuseAddress = true,
  bool reusePort = false,
  int ttl = 1,
})
```

将套接字绑定到给定的 [host] 和 [port]。

当套接字绑定完成并开始监听 [port] 后，返回的 future 会以绑定好的套接字的 [RawDatagramSocket] 完成。

[host] 可以是 [String] 或 [InternetAddress]。如果 [host] 是 [String]，[bind] 会执行一次 [InternetAddress.lookup] 并使用返回列表中的第一个值。要监听回环接口（只允许来自本机的连接），请使用 [InternetAddress.loopbackIPv4] 或 [InternetAddress.loopbackIPv6]。要允许来自任意网络的连接，可使用 [InternetAddress.anyIPv4] 或 [InternetAddress.anyIPv6] 绑定到所有接口，或者使用某个特定接口的 IP 地址。

绑定到同一地址的所有监听器都应设置 [reuseAddress]，否则会因 [SocketException] 而失败。

[reusePort] 指定该端口是否可以被复用。

[ttl] 设置通过此套接字发送的数据报的“生存时间”（time to live）。

## 实例属性

### address

no setter
此套接字使用的地址。

### broadcastEnabled

是否启用了 IPv4 广播。

发送方需要启用 IPv4 广播才能发送 IPv4 广播包。IPv4 广播默认是禁用的。

对于 IPv6，没有通用的广播机制，请改用组播。

### multicastHops

从此套接字发出的组播包所允许的最大网络跳数。

对于 IPv4，这被称为 TTL（生存时间）。

此值默认为 1，这会使组播流量停留在本地网络内。

### multicastInterface

用于发出组播包的网络接口。

值为 `null` 表示由系统选择要使用的网络接口。

默认值为 `null`。

### multicastLoopback

组播流量是否会回环到本机。

组播回环默认是启用的。

### port

no setter
此套接字使用的端口。

### readEventsEnabled

[RawDatagramSocket] 是否应监听 [RawSocketEvent.read] 事件。

默认值为 `true`。

### writeEventsEnabled

[RawDatagramSocket] 是否应监听 [RawSocketEvent.write] 事件。

默认值为 `true`。这是一个一次性监听器，必须再次将 [writeEventsEnabled] 设为 true 才能接收下一次写事件。

## 实例方法

### close

```dart
void close()
```

关闭数据报套接字。

### getRawOption

```dart
Uint8List getRawOption(RawSocketOption option)
```

读取有关 [RawSocket] 的底层信息。

可用选项参见 [RawSocketOption]。

成功时返回 [RawSocketOption.value]。

失败时抛出 [OSError]。

### joinMulticast

```dart
void joinMulticast(
  InternetAddress group, [
  NetworkInterface? interface,
])
```

加入一个组播组。

如果加入组播组时发生错误，会抛出异常。

### leaveMulticast

```dart
void leaveMulticast(
  InternetAddress group, [
  NetworkInterface? interface,
])
```

离开一个组播组。

如果加入组播组时发生错误，会抛出异常。

### receive

```dart
Datagram? receive()
```

接收一个数据报。

如果没有可用的数据报，则返回 `null`。

### send

```dart
int send(List<int> buffer, InternetAddress address, int port)
```

异步发送一个数据报。

返回写入的字节数，其值始终是 [buffer] 的大小或 `0`。

返回值为 `0` 表示发送该数据报会造成阻塞，此时可以重新尝试调用 [send]。

返回值为 [buffer] 的大小，表示已经向操作系统提出了发送该数据报的请求，但并不代表操作系统已成功发送该数据报。如果本地发送数据报失败，会向 [Stream] 添加一个错误事件；如果是网络或远端发生的失败，则不会被报告。

IPv4 UDP 数据报的最大大小为 65535 字节（含数据和头部），但由于操作系统限制和网络最大传输单元（MTU）的影响，实际可用的最大大小通常要小得多。

部分 IPv6 实现可能支持高达 4 GB 的负载（参见 RFC-2675），但这种支持是有限的（参见 RFC-6434），并且已在后续标准中被移除（参见 RFC-8504）。

[Chromium 团队的实验测试](https://groups.google.com/a/chromium.org/g/proto-quic/c/uKWLRh9JPCo) 表明，超过 1350 字节的负载无法被可靠接收。

### setRawOption

```dart
void setRawOption(RawSocketOption option)
```

自定义 [RawSocket] 的行为。

可用选项参见 [RawSocketOption]。

失败时抛出 [OSError]。
