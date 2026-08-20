---
title: RawServerSocket
slug: RawServerSocket-class
---

一个监听套接字。

`RawServerSocket` 提供一个由底层 [RawSocket] 对象组成的流，每建立一个到该监听套接字的连接就对应一个对象。

更多信息请参阅 [RawSocket]。

## 静态方法

### bind

```dart
Future<RawServerSocket> bind(
  address,
  int port, {
  int backlog = 0,
  bool v6Only = false,
  bool shared = false,
})
```

在给定的地址和端口上进行监听。

当返回的 future 完成时，服务器套接字已绑定到给定的 [address] 和 [port]，并已开始监听。

[address] 可以是 [String] 或 [InternetAddress]。如果 [address] 是 [String]，[bind] 将执行一次 [InternetAddress.lookup] 并使用列表中的第一个值。若要监听环回适配器（只允许来自本机的连接），请使用 [InternetAddress.loopbackIPv4] 或 [InternetAddress.loopbackIPv6]。若要允许来自网络的连接，可以使用 [InternetAddress.anyIPv4] 或 [InternetAddress.anyIPv6] 绑定到所有接口，也可以使用特定接口的 IP 地址。

如果使用 IP 版本 6（IPv6）地址，将同时接受 IPv6 和 IPv4 连接。若要仅限制为 IPv6，可通过 [v6Only] 设置仅使用版本 6。

如果 [port] 的值为 `0`，系统将选择一个临时端口。实际使用的端口可以通过 `port` 获取器获取。

可选参数 [backlog] 用于为底层操作系统的监听设置指定监听队列长度。如果 [backlog] 的值为 `0`（默认值），系统将选择一个合理的值。

可选参数 [shared] 指定是否允许其他 RawServerSocket 对象绑定到相同的 [address]、[port] 和 [v6Only] 组合。如果 [shared] 为 `true`，且来自本 isolate 或其他 isolate 的更多 [RawServerSocket] 绑定到该端口，则传入的连接将分配给所有已绑定的 [RawServerSocket]。通过这种方式，连接可以分散到多个 isolate 上处理。

## 实例属性

### address

无设置器（setter）
此套接字使用的地址。

### port

无设置器（setter）
此套接字使用的端口。

## 实例方法

### close

```dart
Future<RawServerSocket> close()
```

关闭套接字。

返回的 future 会在套接字完全关闭且不再绑定时完成。
