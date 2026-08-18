---
title: FileSystemMoveEvent
slug: FileSystemMoveEvent-class
---

File system event for moving of file system objects.

## 构造函数

### new

```dart
FileSystemMoveEvent(String path, bool isDirectory, String? destination)
```

Constructs a new [FileSystemMoveEvent].

## 实例属性

### destination

The destination path of the file being moved.

The destination is `null` if the underlying implementation is unable to identify the destination of the moved file.

The source path is available as [path].
