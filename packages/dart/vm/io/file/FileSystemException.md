---
title: FileSystemException
slug: FileSystemException-class
---

文件操作失败时抛出的异常。

## 构造函数

### new

```dart
const FileSystemException([
  String message = "",
  String? path = "",
  OSError? osError,
])
```

创建一个新的文件系统异常，各部分均为可选参数。

创建异常时，[FileSystemException.message]、[FileSystemException.path] 和 [FileSystemException.osError] 的值分别取自同名的可选参数。

若省略，[message] 和 [path] 默认为空字符串，[osError] 默认为 `null`。

### _fromOSError

```dart
FileSystemException._fromOSError(OSError err, String message, String path)
```

基于 [OSError.errorCode] 创建一个新的文件系统异常。

例如，若 `errorCode == 2`，则会返回一个 [PathNotFoundException]。

## 实例属性

### message

描述该错误的消息。

此消息不包含来自底层操作系统错误的任何详细信息，如需获取这些信息请查看 [osError]。

### osError

底层的操作系统错误。

如果异常并非由操作系统错误引发，则可能为 `null`。

### path

发生错误的文件系统路径。

如果异常与某个文件系统路径没有直接关联，则可能为 `null`。
