---
title: ServiceProtocolInfo
slug: ServiceProtocolInfo-class
---

Service protocol is the protocol that a client like the Observatory could use to access the services provided by the Dart VM for debugging and inspecting Dart programs. This class encapsulates the version number and Uri for accessing this service.

## 实例属性

### majorVersion

The major version of the protocol. If the running Dart environment does not support the service protocol, this is 0.

### minorVersion

The minor version of the protocol. If the running Dart environment does not support the service protocol, this is 0.

### serverUri

The Uri to connect to the debugger client hosted by the service. If the web server is not running, this will be null.

### serverWebSocketUri

no setter
The Uri to connect to the service via web socket. If the web server is not running, this will be null.
