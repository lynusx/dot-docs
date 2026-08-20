---
title: SecurityContext
slug: SecurityContext-class
---

此对象包含建立安全客户端连接时要信任的证书，以及安全服务器要提供的证书链和私钥。

[SecureSocket] 和 [SecureServerSocket] 类将 SecurityContext 作为其 connect 和 bind 方法的参数。

可以从 PEM 或 PKCS12 容器向 SecurityContext 添加证书和密钥。

iOS 说明：部分用于添加、删除和检查证书的方法尚未实现。不过，可以通过 [SecurityContext.defaultContext] 使用平台内置的受信任证书。

## 构造函数

### new

```dart
SecurityContext({bool withTrustedRoots = false})
```

创建一个新的 [SecurityContext]。

默认情况下，创建的 [SecurityContext] 不包含任何密钥或证书，可以通过调用此类的方法来添加。

如果 [withTrustedRoots] 传入 `true`，[SecurityContext] 会预置如下文所述提供的受信任根证书。要获取包含受信任根证书的 [SecurityContext]，通常使用 [SecurityContext.defaultContext] 即可，应优先使用它。但如果需要针对每个连接单独修改包含受信任根证书的 [SecurityContext]，则应使用 [withTrustedRoots]。

## 静态属性

### alpnSupported

no setter
平台是否支持 ALPN。此值目前始终返回 true，未来版本中会被移除。

### defaultContext

no setter
大多数操作在需要安全上下文时所使用的默认安全上下文。

带有可选 `context` 参数的安全网络类，如果省略该参数，就会使用 [defaultContext] 对象。此对象也可以被直接访问和修改。每个 isolate 都有自己独立的 [defaultContext] 对象。[defaultContext] 对象使用一份知名受信任证书颁发机构列表作为其受信任根。在 Linux 和 Windows 上，此列表取自 Mozilla（作为 Firefox 的一部分维护）；在 macOS、iOS 和 Android 上，此列表来自各平台内置的受信任证书存储。

## 实例属性

### allowLegacyUnsafeRenegotiation

如果为 `true`，[SecurityContext] 将允许 TLS 重新协商。重新协商仅在作为客户端时受支持，且 HelloRequest 必须在应用协议的空闲时刻收到。这足以支持在（非流水线的）HTTP/1.1 中，于一次 HTTP 请求和响应之间请求新客户端证书这一遗留用例。注意：重新协商是一项存在很大问题的协议特性，只应在已知安全的环境中，用于与遗留服务器通信。

### minimumTlsProtocolVersion

建立安全连接时使用的最低 TLS 版本。

如果对端不支持 `minimumTlsProtocolVersion` 或更高版本，[SecureSocket.connect] 将抛出 [TlsException]。

修改此值只会影响新建立的连接，现有连接会继续使用与对端协商好的协议。

默认值为 [TlsProtocolVersion.tls1_2]。

## 实例方法

### setAlpnProtocols

```dart
void setAlpnProtocols(List<String> protocols, bool isServer)
```

设置客户端连接或服务器连接所支持的应用层协议列表。TLS 的 ALPN（应用层协议协商）扩展允许客户端在 TLS client hello 消息中发送一份协议列表，服务器从中选择一个并在其 server hello 消息中送回所选协议。

使用同一个 SecurityContext，可以为客户端连接和服务器连接分别设置不同的协议列表。布尔参数 [isServer] 指定是为服务器连接还是客户端连接设置该列表。

### setClientAuthorities

```dart
void setClientAuthorities(String file, {String? password})
```

设置 [SecureServerSocket] 在向连接的客户端请求客户端证书时，会宣称接受的颁发机构名称列表。

[file] 是一个包含被接受的签名颁发机构证书的 PEM 或 PKCS12 文件，颁发机构名称会从这些证书中提取。对于 PKCS12 文件，[password] 是该文件的密码；对于 PEM 文件，[password] 会被忽略。假定文件格式正确，[file] 中的其他内容都会被忽略。

注意：此函数会调用 [File.readAsBytesSync]，会阻塞在文件 IO 上。请优先使用 [setClientAuthoritiesBytes]。

iOS 说明：此调用不受支持。

### setClientAuthoritiesBytes

```dart
void setClientAuthoritiesBytes(
  List<int> authCertBytes, {
  String? password,
})
```

设置 [SecureServerSocket] 在向连接的客户端请求客户端证书时，会宣称接受的颁发机构名称列表。

与 [setClientAuthorities] 类似，但直接接收文件的内容。

### setTrustedCertificates

```dart
void setTrustedCertificates(String file, {String? password})
```

向 [SecureSocket] 客户端连接所使用的受信任 X509 证书集合中添加一个证书。

[file] 是一个 PEM 或 PKCS12 文件的路径，包含 X509 证书，通常是来自证书颁发机构的根证书。对于 PKCS12 文件，[password] 是该文件的密码；对于 PEM 文件，[password] 会被忽略。假定文件格式正确，[file] 中的其他内容都会被忽略。

注意：此函数会调用 [File.readAsBytesSync]，会阻塞在文件 IO 上。请优先使用 [setTrustedCertificatesBytes]。

iOS 说明：在 iOS 上，此调用只接收单个 DER 编码 X509 证书的字节内容。可以多次调用它，向上下文添加多个受信任证书。可以使用 openssl 工具从 PEM 编码的证书获取 DER 编码的证书：

```bash
$ openssl x509 -outform der -in cert.pem -out cert.der
```

### setTrustedCertificatesBytes

```dart
void setTrustedCertificatesBytes(
  List<int> certBytes, {
  String? password,
})
```

向 [SecureSocket] 客户端连接所使用的受信任 X509 证书集合中添加一个证书。

与 [setTrustedCertificates] 类似，但直接接收文件的内容。

### useCertificateChain

```dart
void useCertificateChain(String file, {String? password})
```

设置 [SecureServerSocket] 在建立安全连接时提供的 X509 证书链，包括服务器证书本身。

[file] 是一个 PEM 或 PKCS12 文件，包含一系列 X509 证书：从根颁发机构和中间颁发机构开始，构成签名到服务器证书的证书链，并以服务器证书结尾。服务器证书对应的私钥通过 [usePrivateKey] 设置。对于 PKCS12 文件，[password] 是该文件的密码；对于 PEM 文件，[password] 会被忽略。假定文件格式正确，[file] 中的其他内容都会被忽略。

注意：此函数会调用 [File.readAsBytesSync]，会阻塞在文件 IO 上。请优先使用 [useCertificateChainBytes]。

iOS 说明：如上所述，[usePrivateKey] 同时完成了此调用和它自身两者的工作。在 iOS 上，此调用是空操作。

### useCertificateChainBytes

```dart
void useCertificateChainBytes(
  List<int> chainBytes, {
  String? password,
})
```

设置 [SecureServerSocket] 在建立安全连接时提供的 X509 证书链，包括服务器证书本身。

与 [useCertificateChain] 类似，但直接接收文件的内容。

### usePrivateKey

```dart
void usePrivateKey(String file, {String? password})
```

设置服务器证书或客户端证书对应的私钥。

使用此 SecurityContext 的安全连接会用此密钥配合服务器或客户端证书来签名和解密消息。[file] 是一个 PEM 或 PKCS12 文件的路径，包含一个使用 [password] 加密的私钥。假定文件格式正确，[file] 中的其他内容都会被忽略。也可以使用未加密的文件，但这并不常见。

注意：此函数会调用 [File.readAsBytesSync]，会阻塞在文件 IO 上。请优先使用 [usePrivateKeyBytes]。

iOS 说明：仅支持 PKCS12 数据，且应同时包含私钥和证书链。在 iOS 上，用此数据调用一次 [usePrivateKey]，即可替代分别调用 [useCertificateChain] 和 [usePrivateKey] 两次。

### usePrivateKeyBytes

```dart
void usePrivateKeyBytes(List<int> keyBytes, {String? password})
```

设置服务器证书或客户端证书对应的私钥。

与 [usePrivateKey] 类似，但以字节列表的形式接收文件内容。
