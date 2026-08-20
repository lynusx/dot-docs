---
title: RawSecureSocket
slug: RawSecureSocket-class
---

`RawSecureSocket` 提供一个安全（SSL 或 TLS）的网络连接。

调用 RawSecureSocket.connect 可以建立到服务器的客户端连接。使用 [RawSecureServerSocket] 创建的安全服务器，也会返回表示安全连接服务器端的 `RawSecureSocket` 对象。服务器提供的证书会使用 [SecurityContext] 对象中设置的受信任证书进行校验。默认的 [SecurityContext] 对象内置了一组知名证书颁发机构的受信任根证书。

更多信息参见 [RawSocket]。

## 静态方法

### connect

```dart
Future<RawSecureSocket> connect(
  host,
  int port, {
  SecurityContext? context,
  bool onBadCertificate(X509Certificate certificate)?,
  void keyLog(String line)?,
  List<String>? supportedProtocols,
  Duration? timeout,
})
```

构造一个新的安全客户端套接字，并将其连接到给定的主机和端口。

返回的 [Future] 会在连接完成、可供订阅时以 [RawSecureSocket] 完成。

服务器提供的证书会使用 SecurityContext 对象中设置的受信任证书进行校验。如果客户端通过 [SecurityContext.useCertificateChain] 和 [SecurityContext.usePrivateKey] 设置了证书和密钥，且服务器请求客户端证书，则该客户端证书会被发送给服务器。

[onBadCertificate] 是一个可选的处理器，用于处理无法验证的证书。该处理器会接收到 [X509Certificate]，可以检查它并决定（或让用户决定）是否接受此连接。该处理器应返回 true 以继续 [RawSecureSocket] 连接。

[onBadCertificate] 是一个可选的处理器，用于处理无法验证的证书。该处理器会接收到 [X509Certificate]，可以检查它并决定（或让用户决定）是否接受此连接。该处理器应返回 true 以继续 [SecureSocket] 连接。

[keyLog] 是一个可选的回调，会在与服务器交换新的 TLS 密钥时被调用。每次调用时，[keyLog] 都会收到一行 [NSS Key Log Format](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/NSS/Key_Log_Format) 格式的文本。将这些行写入文件后，[Wireshark](https://gitlab.com/wireshark/wireshark/-/wikis/TLS#tls-decryption) 之类的工具就可以解密通过此套接字发送的内容。这是为了便于在网络层面调试安全套接字，不应在生产代码中使用。例如：

```dart
final log = File('keylog.txt');
final socket = await SecureSocket.connect('www.example.com', 443,
    keyLog: (line) => log.writeAsStringSync(line, mode: FileMode.append));
```

[supportedProtocols] 是一个可选的协议列表（按优先级从高到低排列），用于与服务器进行 ALPN 协议协商。示例值有 "http/1.1" 或 "h2"。协商选定的协议可以通过 [RawSecureSocket.selectedProtocol] 获取。

### secure

```dart
Future<RawSecureSocket> secure(
  RawSocket socket, {
  StreamSubscription<RawSocketEvent>? subscription,
  host,
  SecurityContext? context,
  bool onBadCertificate(X509Certificate certificate)?,
  void keyLog(String line)?,
  List<String>? supportedProtocols,
})
```

在已有连接上发起 TLS。

接收一个已连接的 [socket]，并开始客户端 TLS 握手，使通信变为安全通信。当返回的 future 完成时，[RawSecureSocket] 已完成 TLS 握手。使用此函数要求连接的另一端已准备好进行 TLS 握手。

如果 [socket] 已经有一个订阅，请通过 [subscription] 参数传入该已有订阅。[secure] 操作会接管该订阅，用自己的安全处理逻辑替换其处理器。调用方之后不得再触碰此订阅。传入一个已暂停的订阅是错误的用法。

如果传入了 [host] 参数，它会被用作 TLS 握手的主机名。如果未传入 [host]，则会使用 [socket] 中的主机名。[host] 可以是 [String] 或 [InternetAddress]。

[onBadCertificate] 是一个可选的处理器，用于处理无法验证的证书。该处理器会接收到 [X509Certificate]，可以检查它并决定（或让用户决定）是否接受此连接。该处理器应返回 true 以继续 [SecureSocket] 连接。

[keyLog] 是一个可选的回调，会在与服务器交换新的 TLS 密钥时被调用。每次调用时，[keyLog] 都会收到一行 [NSS Key Log Format](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/NSS/Key_Log_Format) 格式的文本。将这些行写入文件后，[Wireshark](https://gitlab.com/wireshark/wireshark/-/wikis/TLS#tls-decryption) 之类的工具就可以解密通过此套接字发送的内容。这是为了便于在网络层面调试安全套接字，不应在生产代码中使用。例如：

```dart
final log = File('keylog.txt');
final socket = await SecureSocket.connect('www.example.com', 443,
    keyLog: (line) => log.writeAsStringSync(line, mode: FileMode.append));
```

[supportedProtocols] 是一个可选的协议列表（按优先级从高到低排列），用于与服务器进行 ALPN 协议协商。示例值有 "http/1.1" 或 "h2"。协商选定的协议可以通过 [SecureSocket.selectedProtocol] 获取。

调用此函数 _不会_ 触发 DNS 主机查询。如果传入的 [host] 是 [String]，最终得到的 [SecureSocket] 所对应的 [InternetAddress] 会以传入的 [host] 作为其 host 值，并以已连接套接字的互联网地址作为其 address 值。

参数的更多信息参见 [connect]。

### secureServer

```dart
Future<RawSecureSocket> secureServer(
  RawSocket socket,
  SecurityContext? context, {
  StreamSubscription<RawSocketEvent>? subscription,
  List<int>? bufferedData,
  bool requestClientCertificate = false,
  bool requireClientCertificate = false,
  List<String>? supportedProtocols,
})
```

在已有的服务器连接上发起 TLS。

接收一个已连接的 [socket]，并开始服务器端 TLS 握手，使通信变为安全通信。当返回的 future 完成时，[RawSecureSocket] 已完成 TLS 握手。使用此函数要求连接的另一端即将发起 TLS 握手。

如果 [socket] 已经有一个订阅，请通过 [subscription] 参数传入该已有订阅。[secureServer] 操作会接管该订阅，用自己的安全处理逻辑替换其处理器。调用方之后不得再触碰此订阅。传入一个已暂停的订阅是错误的用法。

如果 TLS 握手的部分数据已经从套接字中读取，可以通过 [bufferedData] 参数传入这部分数据。这部分数据会在套接字上其他可用数据之前被处理。

参数的更多信息参见 [RawSecureServerSocket.bind]。

### startConnect

```dart
Future<ConnectionTask<RawSecureSocket>> startConnect(
  host,
  int port, {
  SecurityContext? context,
  bool onBadCertificate(X509Certificate certificate)?,
  void keyLog(String line)?,
  List<String>? supportedProtocols,
})
```

类似 [connect]，但返回一个以 [ConnectionTask] 完成的 [Future]；如果不再需要该 [RawSecureSocket]，可以取消该任务。

## 实例属性

### peerCertificate

no setter
获取已连接 RawSecureSocket 的对端证书。如果此 RawSecureSocket 是安全套接字连接的服务器端，[peerCertificate] 将返回客户端证书；如果未收到客户端证书，则返回 null。如果它是客户端端，[peerCertificate] 将返回服务器的证书。

### selectedProtocol

no setter
协议协商过程中选定的协议。

如果通信双方中有一方不支持 ALPN、未指定支持的 ALPN 协议列表，或客户端与服务器之间没有共同协议，则返回 null。

## 实例方法

### renegotiate

```dart
void renegotiate({
  bool useSessionCache = true,
  bool requestClientCertificate = false,
  bool requireClientCertificate = false,
})
```

不执行任何操作。

最初的设计意图是允许对现有安全连接进行 TLS 重新协商。
