---
title: RawSecureSocket
slug: RawSecureSocket-class
---

`RawSecureSocket` provides a secure (SSL or TLS) network connection.

Client connections to a server are provided by calling RawSecureSocket.connect.  A secure server, created with [RawSecureServerSocket], also returns `RawSecureSocket` objects representing the server end of a secure connection. The certificate provided by the server is checked using the trusted certificates set in the [SecurityContext] object. The default [SecurityContext] object contains a built-in set of trusted root certificates for well-known certificate authorities.

See [RawSocket] for more information.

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

Constructs a new secure client socket and connect it to the given host on the given port.

The returned [Future] is completed with the [RawSecureSocket] when it is connected and ready for subscription.

The certificate provided by the server is checked using the trusted certificates set in the SecurityContext object If a certificate and key are set on the client, using [SecurityContext.useCertificateChain] and [SecurityContext.usePrivateKey], and the server asks for a client certificate, then that client certificate is sent to the server.

[onBadCertificate] is an optional handler for unverifiable certificates. The handler receives the [X509Certificate], and can inspect it and decide (or let the user decide) whether to accept the connection or not.  The handler should return true to continue the [RawSecureSocket] connection.

[onBadCertificate] is an optional handler for unverifiable certificates. The handler receives the [X509Certificate], and can inspect it and decide (or let the user decide) whether to accept the connection or not.  The handler should return true to continue the [SecureSocket] connection.

[keyLog] is an optional callback that will be called when new TLS keys are exchanged with the server. [keyLog] will receive one line of text in [NSS Key Log Format](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/NSS/Key_Log_Format) for each call. Writing these lines to a file will allow tools (such as [Wireshark](https://gitlab.com/wireshark/wireshark/-/wikis/TLS#tls-decryption)) to decrypt content sent through this socket. This is meant to allow network-level debugging of secure sockets and should not be used in production code. For example:
```dart
final log = File('keylog.txt');
final socket = await SecureSocket.connect('www.example.com', 443,
    keyLog: (line) => log.writeAsStringSync(line, mode: FileMode.append));
```

[supportedProtocols] is an optional list of protocols (in decreasing order of preference) to use during the ALPN protocol negotiation with the server.  Example values are "http/1.1" or "h2".  The selected protocol can be obtained via [RawSecureSocket.selectedProtocol].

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

Initiates TLS on an existing connection.

Takes an already connected [socket] and starts client side TLS handshake to make the communication secure. When the returned future completes the [RawSecureSocket] has completed the TLS handshake. Using this function requires that the other end of the connection is prepared for TLS handshake.

If the [socket] already has a subscription, pass the existing subscription in the [subscription] parameter. The [secure] operation will take over the subscription by replacing the handlers with it own secure processing. The caller must not touch this subscription anymore. Passing a paused subscription is an error.

If the [host] argument is passed it will be used as the host name for the TLS handshake. If [host] is not passed the host name from the [socket] will be used. The [host] can be either a [String] or an [InternetAddress].

[onBadCertificate] is an optional handler for unverifiable certificates. The handler receives the [X509Certificate], and can inspect it and decide (or let the user decide) whether to accept the connection or not.  The handler should return true to continue the [SecureSocket] connection.

[keyLog] is an optional callback that will be called when new TLS keys are exchanged with the server. [keyLog] will receive one line of text in [NSS Key Log Format](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/NSS/Key_Log_Format) for each call. Writing these lines to a file will allow tools (such as [Wireshark](https://gitlab.com/wireshark/wireshark/-/wikis/TLS#tls-decryption)) to decrypt content sent through this socket. This is meant to allow network-level debugging of secure sockets and should not be used in production code. For example:
```dart
final log = File('keylog.txt');
final socket = await SecureSocket.connect('www.example.com', 443,
    keyLog: (line) => log.writeAsStringSync(line, mode: FileMode.append));
```

[supportedProtocols] is an optional list of protocols (in decreasing order of preference) to use during the ALPN protocol negotiation with the server.  Example values are "http/1.1" or "h2".  The selected protocol can be obtained via [SecureSocket.selectedProtocol].

Calling this function will _not_ cause a DNS host lookup. If the [host] passed is a [String] the [InternetAddress] for the resulting [SecureSocket] will have this passed in [host] as its host value and the internet address of the already connected socket as its address value.

See [connect] for more information on the arguments.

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

Initiates TLS on an existing server connection.

Takes an already connected [socket] and starts server side TLS handshake to make the communication secure. When the returned future completes the [RawSecureSocket] has completed the TLS handshake. Using this function requires that the other end of the connection is going to start the TLS handshake.

If the [socket] already has a subscription, pass the existing subscription in the [subscription] parameter. The [secureServer] operation will take over the subscription by replacing the handlers with it own secure processing. The caller must not touch this subscription anymore. Passing a paused subscription is an error.

If some of the data of the TLS handshake has already been read from the socket this data can be passed in the [bufferedData] parameter. This data will be processed before any other data available on the socket.

See [RawSecureServerSocket.bind] for more information on the arguments.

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

Like [connect], but returns a [Future] that completes with a [ConnectionTask] that can be cancelled if the [RawSecureSocket] is no longer needed.

## 实例属性

### peerCertificate
no setter
Get the peer certificate for a connected RawSecureSocket.  If this RawSecureSocket is the server end of a secure socket connection, [peerCertificate] will return the client certificate, or null, if no client certificate was received.  If it is the client end, [peerCertificate] will return the server's certificate.

### selectedProtocol
no setter
The protocol which was selected during protocol negotiation.

Returns null if one of the peers does not have support for ALPN, did not specify a list of supported ALPN protocols or there was no common protocol between client and server.

## 实例方法

### renegotiate

```dart
void renegotiate({
  bool useSessionCache = true,
  bool requestClientCertificate = false,
  bool requireClientCertificate = false,
})
```

Does nothing.

The original intent was to allow TLS renegotiation of existing secure connections.

