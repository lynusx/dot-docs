---
title: ResourceHandle
slug: ResourceHandle-class
---

对操作系统资源句柄的一层包装，使其可以作为 [SocketMessage] 的一部分通过 Socket 传递。

## 构造函数

### fromFile

```dart
ResourceHandle.fromFile(RandomAccessFile file)
```

围绕一个已打开的文件创建包装。

### fromRawDatagramSocket

```dart
ResourceHandle.fromRawDatagramSocket(RawDatagramSocket socket)
```

围绕一个已打开的原始数据报套接字创建包装。

### fromRawSocket

```dart
ResourceHandle.fromRawSocket(RawSocket socket)
```

围绕一个已打开的原始套接字创建包装。

### fromSocket

```dart
ResourceHandle.fromSocket(Socket socket)
```

围绕一个已打开的套接字创建包装。

### fromStdin

```dart
ResourceHandle.fromStdin(Stdin stdin)
```

围绕当前 stdin 创建包装。

### fromStdout

```dart
ResourceHandle.fromStdout(Stdout stdout)
```

围绕当前 stdout 创建包装。

## 实例方法

### toFile

```dart
RandomAccessFile toFile()
```

从资源句柄中提取已打开的文件。

在接收 stdin、stdout 句柄以及读写管道时，也可以使用此方法。

由于 [ResourceHandle] 表示单个操作系统资源，调用此方法后不能再调用 [toFile]、[toSocket]、[toRawSocket]、[toRawDatagramSocket]、[toReadPipe]、[toWritePipe] 中的任何一个。

如果此资源句柄不是文件或标准输入输出句柄，返回的 [RandomAccessFile] 的行为完全未定义。请务必小心，避免错误地使用句柄。

### toRawDatagramSocket

```dart
RawDatagramSocket toRawDatagramSocket()
```

从资源句柄中提取已打开的原始数据报套接字。

由于 [ResourceHandle] 表示单个操作系统资源，调用此方法后不能再调用 [toFile]、[toSocket]、[toRawSocket]、[toRawDatagramSocket]、[toReadPipe]、[toWritePipe] 中的任何一个。

如果此资源句柄不是数据报套接字句柄，返回的 [RawDatagramSocket] 的行为完全未定义。请务必小心，避免错误地使用句柄。

### toRawSocket

```dart
RawSocket toRawSocket()
```

从资源句柄中提取已打开的原始套接字。

由于 [ResourceHandle] 表示单个操作系统资源，调用此方法后不能再调用 [toFile]、[toSocket]、[toRawSocket]、[toRawDatagramSocket]、[toReadPipe]、[toWritePipe] 中的任何一个。

如果此资源句柄不是套接字句柄，返回的 [RawSocket] 的行为完全未定义。请务必小心，避免错误地使用句柄。

### toReadPipe

```dart
ReadPipe toReadPipe()
```

从资源句柄中提取读管道。

由于 [ResourceHandle] 表示单个操作系统资源，调用此方法后不能再调用 [toFile]、[toSocket]、[toRawSocket]、[toRawDatagramSocket]、[toReadPipe]、[toWritePipe] 中的任何一个。

如果此资源句柄不是可读管道，返回的 [ReadPipe] 的行为完全未定义。请务必小心，避免错误地使用句柄。

### toSocket

```dart
Socket toSocket()
```

从资源句柄中提取已打开的套接字。

由于 [ResourceHandle] 表示单个操作系统资源，调用此方法后不能再调用 [toFile]、[toSocket]、[toRawSocket]、[toRawDatagramSocket]、[toReadPipe]、[toWritePipe] 中的任何一个。如果此资源句柄不是套接字句柄，返回的 [Socket] 的行为完全未定义。请务必小心，避免错误地使用句柄。

### toWritePipe

```dart
WritePipe toWritePipe()
```

从资源句柄中提取写管道。

由于 [ResourceHandle] 表示单个操作系统资源，调用此方法后不能再调用 [toFile]、[toSocket]、[toRawSocket]、[toRawDatagramSocket]、[toReadPipe]、[toWritePipe] 中的任何一个。

如果此资源句柄不是可写管道，返回的 [ReadPipe] 的行为完全未定义。请务必小心，避免错误地使用句柄。
