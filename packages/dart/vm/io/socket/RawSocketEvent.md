---
title: RawSocketEvent
slug: RawSocketEvent-class
---

[RawDatagramSocket]、[RawSecureSocket] 和 [RawSocket] 的事件。

当套接字状态发生变化时，这些事件对象会被套接字的 [Stream] 行为（例如 [RawSocket.listen]、[RawSocket.forEach]）使用。

```dart
import 'dart:convert';
import 'dart:io';

void main() async {
  final socket = await RawSocket.connect("example.com", 80);

  socket.listen((event) {
    switch (event) {
      case RawSocketEvent.read:
        final data = socket.read();
        if (data != null) {
          print(ascii.decode(data));
        }
        break;
      case RawSocketEvent.write:
        socket.write(ascii.encode('GET /\r\nHost: example.com\r\n\r\n'));
        socket.writeEventsEnabled = false;
        break;
      case RawSocketEvent.readClosed:
        socket.close();
        break;
      case RawSocketEvent.closed:
        break;
      default:
        throw "Unexpected event $event";
    }
  });
}
```

## 静态属性

### closed

表示套接字已关闭的事件。

### read

表示套接字已就绪、可供读取的事件。

### readClosed

表示套接字的读取端已关闭的事件。

### write

表示套接字已就绪、可供写入的事件。
