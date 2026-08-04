---
title: SocketOption
slug: SocketOption-class
---

An option for a socket which is configured using [Socket.setOption].

The [SocketOption] is used as a parameter to [Socket.setOption] and [RawSocket.setOption] to customize the behaviour of the underlying socket.

## 静态属性

### tcpNoDelay
Enable or disable no-delay on the socket. If tcpNoDelay is enabled, the socket will not buffer data internally, but instead write each data chunk as an individual TCP packet.

tcpNoDelay is disabled by default.

