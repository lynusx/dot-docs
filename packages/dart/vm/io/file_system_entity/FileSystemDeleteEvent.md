---
title: FileSystemDeleteEvent
slug: FileSystemDeleteEvent-class
---

File system event for deletion of file system objects.

## 构造函数

### new

```dart
FileSystemDeleteEvent(String path, bool isDirectory)
```

Constructs a new [FileSystemDeleteEvent].

## 实例属性

### isDirectory

no setter
Whether the file system object was a directory.

The value will always be `false` for [FileSystemDeleteEvent].
