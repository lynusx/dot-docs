---
title: SocketOption
slug: SocketOption-class
---

使用 [Socket.setOption] 配置的套接字选项。

[SocketOption] 用作 [Socket.setOption] 和 [RawSocket.setOption] 的参数，用于自定义底层套接字的行为。

## 静态属性

### tcpNoDelay

启用或禁用套接字上的 no-delay。如果启用了 tcpNoDelay，套接字将不会在内部缓冲数据，而是将每个数据块作为单独的 TCP 数据包写入。

tcpNoDelay 默认处于禁用状态。
