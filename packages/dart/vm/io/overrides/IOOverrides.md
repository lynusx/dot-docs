---
title: IOOverrides
slug: IOOverrides-class
---

用于以模拟实现覆盖 `dart:io` 各类 API 的工具。

应通过继承此抽象基类，并覆盖构造 mock 所需的各项操作来使用它。此基类中的实现默认使用真实的 `dart:io` 实现。例如：

```dart
class MyDirectory implements Directory {
  ...
  // Directory 接口的一个实现
  ...
}

void main() {
  IOOverrides.runZoned(() {
    ...
    // 只要使用了 Directory，相关操作就会使用 MyDirectory
    // 而不是 dart:io 的 Directory 实现。
    ...
  }, createDirectory: (String path) => new MyDirectory(path));
}
```

## 静态属性

### global

要在根 [Zone] 中使用的 [IOOverrides]。

这些是将在根 [Zone] 中使用的 [IOOverrides]，也会在未设置 [IOOverrides]、且其一直到根 [Zone] 的所有祖先也都未设置 [IOOverrides] 的 [Zone] 中使用。

## 静态方法

### runWithIOOverrides

```dart
R runWithIOOverrides(R body(), IOOverrides overrides)
```

在一个使用 [overrides] 中给定覆盖项的全新 [Zone] 中运行 [body]。

请注意，[overrides] 应是一个继承自 [IOOverrides] 的类的实例。

### runZoned

```dart
R runZoned(
  R body(), {
  Directory Function(String)? createDirectory,
  Directory Function()? getCurrentDirectory,
  void Function(String)? setCurrentDirectory,
  Directory Function()? getSystemTempDirectory,
  File Function(String)? createFile,
  Future<FileStat> Function(String)? stat,
  FileStat Function(String)? statSync,
  Future<bool> Function(String, String)? fseIdentical,
  bool Function(String, String)? fseIdenticalSync,
  Future<FileSystemEntityType> Function(String, bool)? fseGetType,
  FileSystemEntityType Function(String, bool)? fseGetTypeSync,
  Stream<FileSystemEvent> Function(String, int, bool)? fsWatch,
  bool Function()? fsWatchIsSupported,
  Link Function(String)? createLink,
  Future<Socket> Function(
    dynamic,
    int, {
    dynamic sourceAddress,
    int sourcePort,
    Duration? timeout,
  })?
  socketConnect,
  Future<ConnectionTask<Socket>> Function(
    dynamic,
    int, {
    dynamic sourceAddress,
    int sourcePort,
  })?
  socketStartConnect,
  Future<ServerSocket> Function(
    dynamic,
    int, {
    int backlog,
    bool v6Only,
    bool shared,
  })?
  serverSocketBind,
  Stdin Function()? stdin,
  Stdout Function()? stdout,
  Stdout Function()? stderr,
  @Since("3.10") Never Function(int)? exit,
})
```

在一个使用所提供覆盖项的全新 [Zone] 中运行 [body]。

有关各可选参数的作用，请参阅 [IOOverrides] 中对应方法的文档说明。

## 实例属性

### stderr

no setter
此程序写入的标准错误输出流。

安装此覆盖项后，此获取器会覆盖顶层 `stderr` 获取器的行为。

### stdin

no setter
此程序读取的标准输入数据流。

安装此覆盖项后，此获取器会覆盖顶层 `stdin` 获取器的行为。

### stdout

no setter
此程序写入的标准输出数据流。

安装此覆盖项后，此获取器会覆盖顶层 `stdout` 获取器的行为。

## 实例方法

### createDirectory

```dart
Directory createDirectory(String path)
```

为给定的 [path] 创建一个新的 [Directory] 对象。

安装此覆盖项后，此函数会覆盖 `new Directory()` 和 `new Directory.fromUri()` 的行为。

### createFile

```dart
File createFile(String path)
```

为给定的 [path] 创建一个新的 [File] 对象。

安装此覆盖项后，此函数会覆盖 `new File()` 和 `new File.fromUri()` 的行为。

### createLink

```dart
Link createLink(String path)
```

为给定的 [path] 返回一个新的 [Link] 对象。

安装此覆盖项后，此函数会覆盖 `new Link()` 和 `new Link.fromUri()` 的行为。

### exit

```dart
Never exit(int code)
```

立即以给定的退出码退出 Dart VM 进程。

安装此覆盖项后，此函数会覆盖 `exit(...)` 的行为。

### fsWatch

```dart
Stream<FileSystemEvent> fsWatch(
  String path,
  int events,
  bool recursive,
)
```

返回一个 [FileSystemEvent] 的 [Stream]。

安装此覆盖项后，此函数会覆盖 `FileSystemEntity.watch()` 的行为。

### fsWatchIsSupported

```dart
bool fsWatchIsSupported()
```

当支持 [FileSystemEntity.watch] 时返回 `true`。

安装此覆盖项后，此函数会覆盖 `FileSystemEntity.isWatchSupported` 的行为。

### fseGetType

```dart
Future<FileSystemEntityType> fseGetType(
  String path,
  bool followLinks,
)
```

异步返回 [path] 对应的 [FileSystemEntityType]。

安装此覆盖项后，此函数会覆盖 `FileSystemEntity.type` 的行为。

### fseGetTypeSync

```dart
FileSystemEntityType fseGetTypeSync(String path, bool followLinks)
```

返回 [path] 对应的 [FileSystemEntityType]。

安装此覆盖项后，此函数会覆盖 `FileSystemEntity.typeSync` 的行为。

### fseIdentical

```dart
Future<bool> fseIdentical(String path1, String path2)
```

异步返回一个布尔值，指示 [path1] 和 [path2] 是否指向同一个文件系统对象，若是则返回 `true`。

安装此覆盖项后，此函数会覆盖 `FileSystemEntity.identical` 的行为。

### fseIdenticalSync

```dart
bool fseIdenticalSync(String path1, String path2)
```

若 [path1] 和 [path2] 是指向同一个文件系统对象的路径，则返回 `true`。

安装此覆盖项后，此函数会覆盖 `FileSystemEntity.identicalSync` 的行为。

### getCurrentDirectory

```dart
Directory getCurrentDirectory()
```

返回当前工作目录。

安装此覆盖项后，此函数会覆盖静态获取器 `Directory.current` 的行为。

### getSystemTempDirectory

```dart
Directory getSystemTempDirectory()
```

返回系统临时目录。

安装此覆盖项后，此函数会覆盖 `Directory.systemTemp` 的行为。

### serverSocketBind

```dart
Future<ServerSocket> serverSocketBind(
  address,
  int port, {
  int backlog = 0,
  bool v6Only = false,
  bool shared = false,
})
```

异步返回一个 [ServerSocket]；成功时，该 socket 会连接到给定的地址和端口。

安装此覆盖项后，此函数会覆盖 `ServerSocket.bind(...)` 的行为。

### setCurrentDirectory

```dart
void setCurrentDirectory(String path)
```

将当前工作目录设置为 [path]。

安装此覆盖项后，此函数会覆盖设置器 `Directory.current` 的行为。

### socketConnect

```dart
Future<Socket> socketConnect(
  host,
  int port, {
  sourceAddress,
  int sourcePort = 0,
  Duration? timeout,
})
```

异步返回一个连接到给定主机和端口的 [Socket]。

安装此覆盖项后，此函数会覆盖 `Socket.connect(...)` 的行为。

### socketStartConnect

```dart
Future<ConnectionTask<Socket>> socketStartConnect(
  host,
  int port, {
  sourceAddress,
  int sourcePort = 0,
})
```

异步返回一个 [ConnectionTask]；成功时，它会连接到给定的主机和端口。

安装此覆盖项后，此函数会覆盖 `Socket.startConnect(...)` 的行为。

### stat

```dart
Future<FileStat> stat(String path)
```

异步返回 [path] 对应的 [FileStat] 信息。

安装此覆盖项后，此函数会覆盖 `FileStat.stat()` 的行为。

### statSync

```dart
FileStat statSync(String path)
```

返回 [path] 对应的 [FileStat] 信息。

安装此覆盖项后，此函数会覆盖 `FileStat.statSync()` 的行为。
