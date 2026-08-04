---
title: ResourceHandle
slug: ResourceHandle-class
---

A wrapper around OS resource handle so it can be passed via Socket as part of [SocketMessage].

## 构造函数

### fromFile

```dart
ResourceHandle.fromFile(RandomAccessFile file)
```

Creates wrapper around opened file.

### fromRawDatagramSocket

```dart
ResourceHandle.fromRawDatagramSocket(RawDatagramSocket socket)
```

Creates wrapper around opened raw datagram socket.

### fromRawSocket

```dart
ResourceHandle.fromRawSocket(RawSocket socket)
```

Creates wrapper around opened raw socket.

### fromSocket

```dart
ResourceHandle.fromSocket(Socket socket)
```

Creates wrapper around opened socket.

### fromStdin

```dart
ResourceHandle.fromStdin(Stdin stdin)
```

Creates wrapper around current stdin.

### fromStdout

```dart
ResourceHandle.fromStdout(Stdout stdout)
```

Creates wrapper around current stdout.

## 实例方法

### toFile

```dart
RandomAccessFile toFile()
```

Extracts opened file from resource handle.

This can also be used when receiving stdin and stdout handles and read and write pipes.

Since the [ResourceHandle] represents a single OS resource, none of [toFile], [toSocket], [toRawSocket], or [toRawDatagramSocket], [toReadPipe], [toWritePipe], can be called after a call to this method.

If this resource handle is not a file or stdio handle, the behavior of the returned [RandomAccessFile] is completely unspecified. Be very careful to avoid using a handle incorrectly.

### toRawDatagramSocket

```dart
RawDatagramSocket toRawDatagramSocket()
```

Extracts opened raw datagram socket from resource handle.

Since the [ResourceHandle] represents a single OS resource, none of [toFile], [toSocket], [toRawSocket], or [toRawDatagramSocket], [toReadPipe], [toWritePipe], can be called after a call to this method.

If this resource handle is not a datagram socket handle, the behavior of the returned [RawDatagramSocket] is completely unspecified. Be very careful to avoid using a handle incorrectly.

### toRawSocket

```dart
RawSocket toRawSocket()
```

Extracts opened raw socket from resource handle.

Since the [ResourceHandle] represents a single OS resource, none of [toFile], [toSocket], [toRawSocket], or [toRawDatagramSocket], [toReadPipe], [toWritePipe], can be called after a call to this method.

If this resource handle is not a socket handle, the behavior of the returned [RawSocket] is completely unspecified. Be very careful to avoid using a handle incorrectly.

### toReadPipe

```dart
ReadPipe toReadPipe()
```

Extracts a read pipe from resource handle.

Since the [ResourceHandle] represents a single OS resource, none of [toFile], [toSocket], [toRawSocket], or [toRawDatagramSocket], [toReadPipe], [toWritePipe], can be called after a call to this method.

If this resource handle is not a readable pipe, the behavior of the returned [ReadPipe] is completely unspecified. Be very careful to avoid using a handle incorrectly.

### toSocket

```dart
Socket toSocket()
```

Extracts opened socket from resource handle.

Since the [ResourceHandle] represents a single OS resource, none of [toFile], [toSocket], [toRawSocket], or [toRawDatagramSocket], [toReadPipe], [toWritePipe], can be called after a call to this method. If this resource handle is not a socket handle, the behavior of the returned [Socket] is completely unspecified. Be very careful to avoid using a handle incorrectly.

### toWritePipe

```dart
WritePipe toWritePipe()
```

Extracts a write pipe from resource handle.

Since the [ResourceHandle] represents a single OS resource, none of [toFile], [toSocket], [toRawSocket], or [toRawDatagramSocket], [toReadPipe], [toWritePipe], can be called after a call to this method.

If this resource handle is not a writeable pipe, the behavior of the returned [ReadPipe] is completely unspecified. Be very careful to avoid using a handle incorrectly.

