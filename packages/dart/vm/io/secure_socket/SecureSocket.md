---
title: SecureSocket
slug: SecureSocket-class
---

使用 TLS 和 SSL 的 TCP 套接字。

更多信息参见 [Socket]。

## 静态方法

### connect

```dart
Future<SecureSocket> connect(
  host,
  int port, {
  SecurityContext? context,
  bool onBadCertificate(X509Certificate certificate)?,
  void keyLog(String line)?,
  List<String>? supportedProtocols,
  Duration? timeout,
})
```

构造一个新的安全客户端套接字，并将其连接到给定的 [host] 和端口 [port]。

返回的 Future 会在连接完成、可供订阅时以 [SecureSocket] 完成。

服务器提供的证书会使用 SecurityContext 对象中设置的受信任证书进行校验。默认的 SecurityContext 对象内置了一组知名证书颁发机构的受信任根证书。

[onBadCertificate] 是一个可选的处理器，用于处理无法验证的证书。该处理器会接收到 [X509Certificate]，可以检查它并决定（或让用户决定）是否接受此连接。该处理器应返回 true 以继续 [SecureSocket] 连接。

[keyLog] 是一个可选的回调，会在与服务器交换新的 TLS 密钥时被调用。每次调用时，[keyLog] 都会收到一行 [NSS Key Log Format](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/NSS/Key_Log_Format) 格式的文本。将这些行写入文件后，[Wireshark](https://gitlab.com/wireshark/wireshark/-/wikis/TLS#tls-decryption) 之类的工具就可以解密通过此套接字发送的内容。这是为了便于在网络层面调试安全套接字，不应在生产代码中使用。例如：

```dart
final log = File('keylog.txt');
final socket = await SecureSocket.connect('www.example.com', 443,
    keyLog: (line) => log.writeAsStringSync(line, mode: FileMode.append));
```

[supportedProtocols] 是一个可选的协议列表（按优先级从高到低排列），用于与服务器进行 ALPN 协议协商。示例值有 "http/1.1" 或 "h2"。协商选定的协议可以通过 [SecureSocket.selectedProtocol] 获取。

参数 [timeout] 用于指定等待建立连接的最长允许时间。如果 [timeout] 超过系统级别的超时时长，超时可能会比 [timeout] 指定的时间更早发生。超时后会抛出 [SocketException]，并取消所有正在进行的、针对 [host] 的连接尝试。

### secure

```dart
Future<SecureSocket> secure(
  Socket socket, {
  host,
  SecurityContext? context,
  bool onBadCertificate(X509Certificate certificate)?,
  void keyLog(String line)?,
  List<String>? supportedProtocols,
})
```

在已有连接上发起 TLS。

接收一个已连接的 [socket]，并开始客户端 TLS 握手，使通信变为安全通信。当返回的 future 完成时，[SecureSocket] 已完成 TLS 握手。使用此函数要求连接的另一端已准备好进行 TLS 握手。

如果 [socket] 已经有一个订阅，该订阅将不再接收任何事件。在大多数情况下，开始 TLS 握手前先对该订阅调用 [StreamSubscription.pause] 才是正确的做法。

传入的 [socket] 会被关闭，之后不可再使用。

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
Future<SecureSocket> secureServer(
  Socket socket,
  SecurityContext? context, {
  List<int>? bufferedData,
  bool requestClientCertificate = false,
  bool requireClientCertificate = false,
  List<String>? supportedProtocols,
})
```

在已有的服务器连接上发起 TLS。

接收一个已连接的 [socket]，并开始服务器端 TLS 握手，使通信变为安全通信。当返回的 future 完成时，[SecureSocket] 已完成 TLS 握手。使用此函数要求连接的另一端即将发起 TLS 握手。

如果 [socket] 已经有一个订阅，该订阅将不再接收任何事件。在大多数情况下，开始 TLS 握手前先对该订阅调用 [StreamSubscription.pause] 才是正确的做法。

如果 TLS 握手的部分数据已经从套接字中读取，可以通过 [bufferedData] 参数传入这部分数据。这部分数据会在套接字上其他可用数据之前被处理。

参数的更多信息参见 [SecureServerSocket.bind]。

### startConnect

```dart
Future<ConnectionTask<SecureSocket>> startConnect(
  host,
  int port, {
  SecurityContext? context,
  bool onBadCertificate(X509Certificate certificate)?,
  void keyLog(String line)?,
  List<String>? supportedProtocols,
})
```

类似 [connect]，但返回一个以 [ConnectionTask] 完成的 [Future]；如果不再需要该 [SecureSocket]，可以取消该任务。

## 实例属性

### peerCertificate

no setter
已连接 SecureSocket 的对端证书。

如果此 [SecureSocket] 是安全套接字连接的服务器端，[peerCertificate] 将返回客户端证书；如果未收到客户端证书，则返回 `null`。如果此套接字是客户端端，[peerCertificate] 将返回服务器的证书。

### selectedProtocol

no setter
ALPN 协议协商过程中选定的协议。

如果通信双方中有一方不支持 ALPN、未指定支持的 ALPN 协议列表，或客户端与服务器之间没有共同协议，则返回 `null`。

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
