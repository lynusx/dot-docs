---
title: RawSecureServerSocket
slug: RawSecureServerSocket-class
---

一个服务器 socket，提供由低层 [RawSecureSocket] 组成的流。

更多信息参见 [RawSecureSocket]。

## 静态方法

### bind

```dart
Future<RawSecureServerSocket> bind(
  address,
  int port,
  SecurityContext? context, {
  int backlog = 0,
  bool v6Only = false,
  bool requestClientCertificate = false,
  bool requireClientCertificate = false,
  List<String>? supportedProtocols,
  bool shared = false,
})
```

在指定的地址和端口上监听。

返回的 Future 完成时，该服务器 socket 就已绑定到给定的 [address] 和 [port]，并开始在其上监听。

[address] 可以是 [String] 或 [InternetAddress]。如果 [address] 是 [String]，[bind] 会执行一次 [InternetAddress.lookup] 并使用结果列表中的第一个值。要仅监听本地回环适配器（只允许来自本机的连接），请使用 [InternetAddress.loopbackIPv4] 或 [InternetAddress.loopbackIPv6]；要允许来自网络的连接，可使用 [InternetAddress.anyIPv4] 或 [InternetAddress.anyIPv6] 绑定所有接口，或使用具体接口的 IP 地址。

如果 [port] 的值为 `0`，系统会选择一个临时端口。可以通过 [port] 获取实际使用的端口。

可选参数 [backlog] 用于指定底层操作系统监听设置的等待队列长度。如果 [backlog] 的值为 `0`（默认值），系统会选择一个合理的值。

传入的客户端连接会使用 [context] 中设置的服务器证书和密钥升级为安全连接。

[address] 必须以数字地址形式给出，不能是主机名。

要请求或要求客户端通过提供 SSL（TLS）客户端证书来进行身份验证，请将可选参数 requestClientCertificate 或 requireClientCertificate 设为 true。要求（require）已隐含请求（request），因此无需同时指定两者。要检查是否收到了客户端证书，可在连接后检查 SecureSocket.peerCertificate；如果未收到证书，结果将为 null。

[supportedProtocols] 是一个可选的协议列表（按优先级从高到低排列），用于与客户端进行 ALPN 协议协商，例如 "http/1.1" 或 "h2"。协商选定的协议可通过 [RawSecureSocket.selectedProtocol] 获取。

可选参数 [shared] 用于指定是否允许其他 [RawSecureServerSocket] 对象绑定到相同的 [address]、[port] 和 [v6Only] 组合。如果 [shared] 为 `true`，且来自本 isolate 或其他 isolate 的更多 [RawSecureServerSocket] 也绑定到了该端口，则传入的连接会被分配到所有已绑定的 [RawSecureServerSocket] 上。以这种方式可以将连接分散到多个 isolate 中处理。

## 实例属性

### address

无设置方法
此 socket 使用的地址。

### port

无设置方法
此 socket 使用的端口。

## 实例方法

### close

```dart
Future<RawSecureServerSocket> close()
```

关闭此 socket。

返回的 Future 会在该 socket 完全关闭且不再绑定时完成。
