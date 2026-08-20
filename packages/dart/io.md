---
title: io
slug: io-library
---

为非 Web 应用提供文件、套接字、HTTP 及其他 I/O 支持。

**重要提示：** 基于浏览器的应用无法使用此库。只有以下类型的应用可以导入并使用 `dart:io` 库：

- 服务器
- 命令行脚本
- Flutter 移动应用
- Flutter 桌面应用

借助此库，你可以操作文件、目录、套接字、进程、HTTP 服务器和客户端等。许多与输入输出相关的操作都是异步的，通过 [Future] 或 [Stream] 来处理，二者均在 [dart:async 库](../dart-async/dart-async-library.html)中定义。

要在代码中使用 `dart:io` 库：

```dart
import 'dart:io';
```

有关 Dart 中 I/O 的介绍，请参阅 [dart:io 库导览](https://dart.dev/guides/libraries/library-tour#dartio)。

## File、Directory 和 Link

[File]、[Directory] 或 [Link] 的实例分别表示原生文件系统中的一个文件、目录或链接。

你可以通过这些类型的对象操作文件系统。例如，你可以重命名文件或目录：

```dart
File myFile = File('myFile.txt');
myFile.rename('yourFile.txt').then((_) => print('file renamed'));
```

[File]、[Directory] 和 [Link] 类提供的许多方法都是异步运行的，并返回一个 [Future]。

## FileSystemEntity

[File]、[Directory] 和 [Link] 都继承自 [FileSystemEntity]。除了作为这些类的父类之外，FileSystemEntity 还提供了一些用于处理路径的静态方法。

要获取某个路径的信息，可以使用 [FileSystemEntity] 的静态方法，例如 [FileSystemEntity.isDirectory]、[FileSystemEntity.isFile] 和 [FileSystemEntity.exists]。由于文件系统访问涉及 I/O，这些方法都是异步的，会返回一个 [Future]。

```dart
FileSystemEntity.isDirectory(myPath).then((isDir) {
  if (isDir) {
    print('$myPath is a directory');
  } else {
    print('$myPath is not a directory');
  }
});
```

## HttpServer 和 HttpClient

[HttpClient] 和 [HttpServer] 类提供了底层的 HTTP 功能。

与其直接使用这些类，不如考虑使用各类 package 中提供的、对开发者更友好且更易组合的 API。

对于 HTTP 客户端，可以看看 [`package:http`](https://pub.dev/packages/http)。

对于 HTTP 服务器，可以查阅 [dart.dev](https://dart.dev/) 上的[编写 HTTP 服务器](https://dart.dev/tutorials/server/httpserver)。

## Process

[Process] 类提供了一种在本机上运行进程的方式。例如，以下代码生成一个进程，递归列出 `web` 目录下的所有文件。

```dart
Process.start('ls', ['-R', 'web']).then((process) {
  stdout.addStream(process.stdout);
  stderr.addStream(process.stderr);
  process.exitCode.then(print);
});
```

使用 [Process.start] 会返回一个 [Future]，当进程启动后，该 Future 会以一个 [Process] 对象完成。借助这个 [Process] 对象，你可以在进程运行期间与其交互。使用 [Process.run] 也会返回一个 [Future]，当生成的进程终止后，该 Future 会以一个 [ProcessResult] 对象完成。这个 [ProcessResult] 对象收集了该进程的输出和退出码。

使用 [Process.start] 时，你需要读取 [Process.stdout] 和 [Process.stderr] 流上的所有数据，否则系统资源不会被释放。

## WebSocket

[WebSocket] 类提供了对 WebSocket 协议的支持，允许客户端和服务器应用之间进行全双工通信。

WebSocket 服务器使用普通的 HTTP 服务器来接受 WebSocket 连接。初始握手是一个 HTTP 请求，随后会升级为 WebSocket 连接。服务器使用 [WebSocketTransformer] 升级该请求，并在返回的 WebSocket 上监听数据。例如，下面是一个监听 WebSocket 上 "ws" 数据的迷你服务器：

```dart import:async
runZoned(() async {
  var server = await HttpServer.bind('127.0.0.1', 4040);
  server.listen((HttpRequest req) async {
    if (req.uri.path == '/ws') {
      var socket = await WebSocketTransformer.upgrade(req);
      socket.listen(handleMsg);
    }
  });
}, onError: (e) => print("An error occurred."));
```

客户端使用 [WebSocket.connect] 方法和一个采用 WebSocket 协议的 URI 连接到 [WebSocket]。客户端可以使用 [WebSocket.add] 方法向 [WebSocket] 写入数据。例如：

```dart
var socket = await WebSocket.connect('ws://127.0.0.1:4040/ws');
socket.add('Hello, World!');
```

可以看看 [websocket_sample](https://github.com/dart-lang/dart-samples/tree/master/html5/web/websockets/basics) 这个应用，它使用 [WebSocket] 与服务器通信。

## Socket 和 ServerSocket

客户端和服务器使用 [Socket] 通过 TCP 协议进行通信。服务器端使用 [ServerSocket]，客户端使用 [Socket]。服务器使用 `bind()` 方法创建一个监听套接字，然后在该套接字上监听传入的连接。例如：

```dart import:convert
ServerSocket.bind('127.0.0.1', 4041)
  .then((serverSocket) {
    serverSocket.listen((socket) {
      socket.transform(utf8.decoder).listen(print);
    });
  });
```

客户端使用 `connect()` 方法连接 [Socket]，该方法返回一个 [Future]。使用 `write()`、`writeln()` 或 `writeAll()` 是通过套接字发送数据最简单的方式。例如：

```dart
Socket.connect('127.0.0.1', 4041).then((socket) {
  socket.write('Hello, World!');
});
```

除 [Socket] 和 [ServerSocket] 外，还可以使用 [RawSocket] 和 [RawServerSocket] 类来更底层地访问异步套接字 IO。

## 标准输出、错误和输入流

此库提供了标准输出流、错误流和输入流，分别名为 [stdout]、[stderr] 和 [stdin]。

[stdout] 和 [stderr] 流都是 [IOSink]，拥有相同的方法和属性。

要向 [stdout] 写入一个字符串：

```dart
stdout.writeln('Hello, World!');
```

要向 [stderr] 写入一个对象列表：

```dart
stderr.writeAll([ 'That ', 'is ', 'an ', 'error.', '\n']);
```

标准输入流是一个真正的 [Stream]，因此它继承了 [Stream] 类的属性和方法。

要从命令行同步读取文本（程序会阻塞，等待用户输入信息）：

```dart
String? inputText = stdin.readLineSync();
```

{@category VM}
