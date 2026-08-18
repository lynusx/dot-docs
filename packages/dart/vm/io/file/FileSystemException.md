---
title: FileSystemException
slug: FileSystemException-class
---

Exception thrown when a file operation fails.

## 构造函数

### new

```dart
const FileSystemException([
  String message = "",
  String? path = "",
  OSError? osError,
])
```

Creates a new file system exception with optional parts.

Creates an exception with [FileSystemException.message], [FileSystemException.path] and [FileSystemException.osError] values take from the optional parameters of the same name.

The [message] and [path] path defaults to empty strings if omitted, and [osError] defaults to `null`.

### _fromOSError

```dart
FileSystemException._fromOSError(OSError err, String message, String path)
```

Create a new file system exception based on an [OSError.errorCode].

For example, if `errorCode == 2` then a [PathNotFoundException] will be returned.

## 实例属性

### message

Message describing the error.

The message does not include any detailed information from the underlying OS error. Check [osError] for that information.

### osError

The underlying OS error.

Can be `null` if the exception is not raised due to an OS error.

### path

The file system path on which the error occurred.

Can be `null` if the exception does not relate directly to a file system path.
