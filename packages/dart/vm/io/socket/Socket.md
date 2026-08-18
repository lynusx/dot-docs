---
title: Socket
slug: Socket-class
---

A TCP connection between two sockets.

A _socket connection_ connects a _local_ socket to a _remote_ socket. Data, as [Uint8List]s, is received by the local socket, made available by the [Stream] interface of this class, and can be sent to the remote socket through the [IOSink] interface of this class.

Transmission of the data sent through the [IOSink] interface may be delayed unless [SocketOption.tcpNoDelay] is set with [Socket.setOption].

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

Creates a new socket connection to the host and port and returns a [Future] that will complete with either a [Socket] once connected or an error if the host-lookup or connection failed.

[host] can either be a [String] or an [InternetAddress]. If [host] is a [String], [connect] will perform a [InternetAddress.lookup] and try all returned [InternetAddress]es, until connected. Unless a connection was established, the error from the first failing connection is returned.

The argument [sourceAddress] can be used to specify the local address to bind when making the connection. The [sourceAddress] can either be a [String] or an [InternetAddress]. If a [String] is passed it must hold a numeric IP address.

The [sourcePort] defines the local port to bind to. If [sourcePort] is not specified or zero, a port will be chosen.

The argument [timeout] is used to specify the maximum allowed time to wait for a connection to be established. If [timeout] is longer than the system level timeout duration, a timeout may occur sooner than specified in [timeout]. On timeout, a [SocketException] is thrown and all ongoing connection attempts to [host] are cancelled.

### startConnect

```dart
Future<ConnectionTask<Socket>> startConnect(
  host,
  int port, {
  sourceAddress,
  int sourcePort = 0,
})
```

Like [connect], but returns a [Future] that completes with a [ConnectionTask] that can be cancelled if the [Socket] is no longer needed.

## 实例属性

### address

no setter
The [InternetAddress] used to connect this socket.

Throws a [SocketException] if the socket is closed.

### port

no setter
The port used by this socket.

Throws a [SocketException] if the socket is closed. The port is 0 if the socket is a Unix domain socket.

### remoteAddress

no setter
The remote [InternetAddress] connected to by this socket.

Throws a [SocketException] if the socket is closed.

### remotePort

no setter
The remote port connected to by this socket.

Throws a [SocketException] if the socket is closed. The port is 0 if the socket is a Unix domain socket.

## 实例方法

### addError

```dart
void addError(Object error, [StackTrace? stackTrace])
```

Unsupported operation on sockets.

This method, which is inherited from [IOSink], is not supported on sockets, and **must not** be called. Sockets have no way to report errors, so any error passed in to a socket using [addError] would be lost.

### destroy

```dart
void destroy()
```

Destroys the socket in both directions.

Calling [destroy] will make the send a close event on the stream and will no longer react on data being piped to it.

Call [close] (inherited from [IOSink]) to only close the [Socket] for sending data.

### getRawOption

```dart
Uint8List getRawOption(RawSocketOption option)
```

Reads low level information about the [RawSocket].

See [RawSocketOption] for available options.

Returns the [RawSocketOption.value] on success.

Throws an [OSError] on failure and a [SocketException] if the socket has been destroyed or upgraded to a secure socket.

### setOption

```dart
bool setOption(SocketOption option, bool enabled)
```

Customizes the [RawSocket].

See [SocketOption] for available options.

Returns `true` if the option was set successfully, false otherwise.

Throws a [SocketException] if the socket has been destroyed or upgraded to a secure socket.

### setRawOption

```dart
void setRawOption(RawSocketOption option)
```

Customizes the [RawSocket].

See [RawSocketOption] for available options.

Throws an [OSError] on failure and a [SocketException] if the socket has been destroyed or upgraded to a secure socket.
