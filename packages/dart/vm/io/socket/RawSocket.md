---
title: RawSocket
slug: RawSocket-class
---

A TCP connection.

A _socket connection_ connects a _local_ socket to a _remote_ socket. Data, as [Uint8List]s, is received by the local socket and made available by the [read] method, and can be sent to the remote socket through the [write] method.

The [Stream] interface of this class provides event notification about when a certain change has happened, for example when data has become available ([RawSocketEvent.read]) or when the remote end has stopped listening ([RawSocketEvent.closed]).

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

Creates a new socket connection to the host and port.

Returns a [Future] that will complete with either a [RawSocket] once connected, or an error if the host-lookup or connection failed.

The [host] can either be a [String] or an [InternetAddress]. If [host] is a [String], [connect] will perform a [InternetAddress.lookup] and try all returned [InternetAddress]es, until connected. If IPv4 and IPv6 addresses are both available then connections over IPv4 are preferred. If no connection can be established then the error from the first failing connection is returned.

The argument [sourceAddress] can be used to specify the local address to bind when making the connection. The [sourceAddress] can either be a [String] or an [InternetAddress]. If a [String] is passed it must hold a numeric IP address.

The [sourcePort] defines the local port to bind to. If [sourcePort] is not specified or zero, a port will be chosen.

The argument [timeout] is used to specify the maximum allowed time to wait for a connection to be established. If [timeout] is longer than the system level timeout duration, a timeout may occur sooner than specified in [timeout]. On timeout, a [SocketException] is thrown and all ongoing connection attempts to [host] are cancelled.

### startConnect

```dart
Future<ConnectionTask<RawSocket>> startConnect(
  host,
  int port, {
  sourceAddress,
  int sourcePort = 0,
})
```

Like [connect], but returns a [Future] that completes with a [ConnectionTask] that can be cancelled if the [RawSocket] is no longer needed.

## 实例属性

### address

no setter
The [InternetAddress] used to connect this socket.

Throws a [SocketException] if the socket is closed.

### port

no setter
The port used by this socket.

Throws a [SocketException] if the socket is closed.

### readEventsEnabled

Set or get, if the [RawSocket] should listen for [RawSocketEvent.read] and [RawSocketEvent.readClosed] events. Default is `true`.

Warning: setting [readEventsEnabled] to `false` might prevent socket from fully closing when [SocketDirection.receive] and [SocketDirection.send] directions are shutdown independently. See [shutdown] for more details.

### remoteAddress

no setter
The remote [InternetAddress] connected to by this socket.

Throws a [SocketException] if the socket is closed.

### remotePort

no setter
The remote port connected to by this socket.

Throws a [SocketException] if the socket is closed.

### writeEventsEnabled

Set or get, if the [RawSocket] should listen for [RawSocketEvent.write] events. Default is `true`. This is a one-shot listener, and writeEventsEnabled must be set to true again to receive another write event.

## 实例方法

### available

```dart
int available()
```

The number of received and non-read bytes in the socket that can be read.

### close

```dart
Future<RawSocket> close()
```

Closes the socket.

Returns a future that completes with this socket when the underlying connection is completely destroyed.

Calling [close] will never throw an exception and calling it several times is supported. Calling [close] can result in a [RawSocketEvent.readClosed] event.

### getRawOption

```dart
Uint8List getRawOption(RawSocketOption option)
```

Reads low level information about the [RawSocket].

See [RawSocketOption] for available options.

Returns the [RawSocketOption.value] on success.

Throws an [OSError] on failure.

### read

```dart
Uint8List? read([int? len])
```

Read up to [len] bytes from the socket.

This function is non-blocking and will only return data if data is available. The number of bytes read can be less than [len] if fewer bytes are available for immediate reading. If no data is available `null` is returned.

### readMessage

```dart
SocketMessage? readMessage([int? count])
```

Reads a message containing up to [count] bytes from the socket.

This function differs from [read] in that it will also return any [SocketControlMessage] that have been sent.

This function is non-blocking and will only return data if data is available. The number of bytes read can be less than [count] if fewer bytes are available for immediate reading. Length of data buffer in [SocketMessage] indicates number of bytes read.

Returns `null` if no data is available.

Unsupported by [RawSecureSocket].

Unsupported on Android, Fuchsia, Windows.

### sendMessage

```dart
int sendMessage(
  List<SocketControlMessage> controlMessages,
  List<int> data, [
  int offset = 0,
  int? count,
])
```

Writes socket control messages and data bytes to the socket.

Writes [controlMessages] and up to [count] bytes of [data], starting at [offset], to the socket. If [count] is not provided, as many bytes as possible are written. Use [write] instead if no control messages are required to be sent.

When sent control messages are received, they are retained until the next call to [readMessage], where all currently available control messages are provided as part of the returned [SocketMessage]. Calling [read] will read only data bytes, and will not affect control messages.

The [count] must be positive (greater than zero).

Returns the number of bytes written, which cannot be greater than [count], nor greater than `data.length - offset`. Return value of zero indicates that control messages were not sent.

This function is non-blocking and will only write data if buffer space is available in the socket.

Throws an [OSError] if message could not be sent out.

Unsupported by [RawSecureSocket].

Unsupported on Android, Fuchsia, Windows.

### setOption

```dart
bool setOption(SocketOption option, bool enabled)
```

Customize the [RawSocket].

See [SocketOption] for available options.

Returns `true` if the option was set successfully, `false` otherwise.

### setRawOption

```dart
void setRawOption(RawSocketOption option)
```

Customizes the [RawSocket].

See [RawSocketOption] for available options.

Throws an [OSError] on failure.

### shutdown

```dart
void shutdown(SocketDirection direction)
```

Shuts down the socket in the [direction].

Calling [shutdown] will never throw an exception and calling it several times is supported. Calling shutdown with either [SocketDirection.both] or [SocketDirection.receive] can result in a [RawSocketEvent.readClosed] event.

Warning: [SocketDirection.receive] direction is only considered to be to be fully shutdown once all available data is drained and [RawSocketEvent.readClosed] is dispatched. Shutting down [SocketDirection.receive] and [SocketDirection.send] directions separately without draining the data will lead to socket staying around until the data is drained. This can happen if [readEventsEnabled] is set to `false` or if received data is not [read] in response to these events. This does not apply to shutting down both directions simultaneously using [SocketDirection.both] which will discard all received data instead.

### write

```dart
int write(List<int> buffer, [int offset = 0, int? count])
```

Writes up to [count] bytes of the buffer from [offset] buffer offset to the socket.

The number of successfully written bytes is returned. This function is non-blocking and will only write data if buffer space is available in the socket. This means that the number of successfully written bytes may be less than `count` or even 0.

Transmission of the buffer may be delayed unless [SocketOption.tcpNoDelay] is set with [RawSocket.setOption].

The default value for [offset] is 0, and the default value for [count] is `buffer.length - offset`.
