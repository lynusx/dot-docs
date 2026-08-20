---
title: ServiceProtocolInfo
slug: ServiceProtocolInfo-class
---

服务协议是指诸如 Observatory 之类的客户端可用来访问 Dart VM 为调试和检查 Dart 程序所提供服务的协议。此类封装了访问该服务所需的版本号和 Uri。

## 实例属性

### majorVersion

协议的主版本号。如果当前运行的 Dart 环境不支持服务协议，则为 0。

### minorVersion

协议的次版本号。如果当前运行的 Dart 环境不支持服务协议，则为 0。

### serverUri

用于连接到该服务所托管的调试器客户端的 Uri。如果 Web 服务器未运行，此值将为 `null`。

### serverWebSocketUri

无设置器
用于通过 WebSocket 连接到该服务的 Uri。如果 Web 服务器未运行，此值将为 `null`。
