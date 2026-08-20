---
title: Pipe
slug: Pipe-class
---

一个匿名管道，可用于单向发送数据，即写入 [write] 的数据可以通过 [read] 读取。

在 macOS 和 Linux（不含 Android）上，该管道的 [read] 或 [write] 部分都可以被传输给另一个进程，用于进程间通信。

例如：

```dart
final pipe = await Pipe.create();
final socket = await RawSocket.connect(address, 0);
socket.sendMessage(<SocketControlMessage>[
SocketControlMessage.fromHandles(
    <ResourceHandle>[ResourceHandle.fromReadPipe(pipe.read)])
], 'Hello'.codeUnits);
pipe.write.add('Hello over pipe!'.codeUnits);
await pipe.write.flush();
await pipe.write.close();
```

## 构造函数

### createSync

```dart
Pipe.createSync()
```

同步创建一个匿名管道。

## 实例属性

### read

无 setter
该 [Pipe] 的读取端。

### write

无 setter
该 [Pipe] 的写入端。
