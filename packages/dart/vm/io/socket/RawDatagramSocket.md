---
title: RawDatagramSocket
slug: RawDatagramSocket-class
---

An unbuffered interface to a UDP socket.

The raw datagram socket delivers a [Stream] of [RawSocketEvent]s in the same chunks as the underlying operating system receives them.

Note that the event [RawSocketEvent.readClosed] will never be received as an UDP socket cannot be closed by a remote peer.

It is not the same as a [POSIX raw socket](http://man7.org/linux/man-pages/man7/raw.7.html).

```dart
import 'dart:io';
import 'dart:typed_data';

void main() async {
  // Read the current time from an NTP server.
  final serverAddress = (await InternetAddress.lookup('pool.ntp.org')).first;
  final clientSocket = await RawDatagramSocket.bind(
      serverAddress.type == InternetAddressType.IPv6
          ? InternetAddress.anyIPv6
          : InternetAddress.anyIPv4,
      0);
  final ntpQuery = Uint8List(48);
  ntpQuery[0] = 0x23; // See RFC 5905 7.3

  clientSocket.listen((event) {
    switch (event) {
      case RawSocketEvent.read:
        final datagram = clientSocket.receive();
        // Parse `datagram.data`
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

Binds a socket to the given [host] and [port].

When the socket is bound and has started listening on [port], the returned future completes with the [RawDatagramSocket] of the bound socket.

The [host] can either be a [String] or an [InternetAddress]. If [host] is a [String], [bind] will perform a [InternetAddress.lookup] and use the first value in the list. To listen on the loopback interface, which will allow only incoming connections from the local host, use the value [InternetAddress.loopbackIPv4] or [InternetAddress.loopbackIPv6]. To allow for incoming connection from any network use either one of the values [InternetAddress.anyIPv4] or [InternetAddress.anyIPv6] to bind to all interfaces, or use the IP address of a specific interface.

The [reuseAddress] should be set for all listeners that bind to the same address. Otherwise, it will fail with a [SocketException].

The [reusePort] specifies whether the port can be reused.

The [ttl] sets `time to live` of a datagram sent on the socket.

## 实例属性

### address

no setter
The address used by this socket.

### broadcastEnabled

Whether IPv4 broadcast is enabled.

IPv4 broadcast needs to be enabled by the sender for sending IPv4 broadcast packages. By default IPv4 broadcast is disabled.

For IPv6 there is no general broadcast mechanism. Use multicast instead.

### multicastHops

The maximum network hops for multicast packages originating from this socket.

For IPv4 this is referred to as TTL (time to live).

By default this value is 1 causing multicast traffic to stay on the local network.

### multicastInterface

The network interface used for outgoing multicast packages.

A value of `null` indicate that the system chooses the network interface to use.

By default this value is `null`

### multicastLoopback

Whether multicast traffic is looped back to the host.

By default multicast loopback is enabled.

### port

no setter
The port used by this socket.

### readEventsEnabled

Whether the [RawDatagramSocket] should listen for [RawSocketEvent.read] events.

Default is `true`.

### writeEventsEnabled

Whether the [RawDatagramSocket] should listen for [RawSocketEvent.write] events.

Default is `true`. This is a one-shot listener, and [writeEventsEnabled] must be set to true again to receive another write event.

## 实例方法

### close

```dart
void close()
```

Closes the datagram socket.

### getRawOption

```dart
Uint8List getRawOption(RawSocketOption option)
```

Reads low level information about the [RawSocket].

See [RawSocketOption] for available options.

Returns [RawSocketOption.value] on success.

Throws an [OSError] on failure.

### joinMulticast

```dart
void joinMulticast(
  InternetAddress group, [
  NetworkInterface? interface,
])
```

Joins a multicast group.

If an error occur when trying to join the multicast group, an exception is thrown.

### leaveMulticast

```dart
void leaveMulticast(
  InternetAddress group, [
  NetworkInterface? interface,
])
```

Leaves a multicast group.

If an error occur when trying to join the multicast group, an exception is thrown.

### receive

```dart
Datagram? receive()
```

Receives a datagram.

Returns `null` if there are no datagrams available.

### send

```dart
int send(List<int> buffer, InternetAddress address, int port)
```

Asynchronously sends a datagram.

Returns the number of bytes written. This will always be either the size of [buffer] or `0`.

A return value of `0` indicates that sending the datagram would block and that the [send] call can be tried again.

A return value of the size of [buffer] indicates that a request to transmit the datagram was made to the operating system. It does not indicate that the operating system successfully sent the datagram. If a local failure to send the datagram occurs then an error event will be added to the [Stream]. If a networking or remote failure occurs then it will not be reported.

The maximum size of a IPv4 UDP datagram is 65535 bytes (including both data and headers) but the practical maximum size is likely to be much lower due to operating system limits and the network's maximum transmission unit (MTU).

Some IPv6 implementations may support payloads up to 4GB (see RFC-2675) but that support is limited (see RFC-6434) and has been removed in later standards (see RFC-8504).

[Emperical testing by the Chromium team](https://groups.google.com/a/chromium.org/g/proto-quic/c/uKWLRh9JPCo) suggests that payloads later than 1350 cannot be reliably received.

### setRawOption

```dart
void setRawOption(RawSocketOption option)
```

Customizes the [RawSocket].

See [RawSocketOption] for available options.

Throws an [OSError] on failure.
