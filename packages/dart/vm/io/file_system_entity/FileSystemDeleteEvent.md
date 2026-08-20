---
title: FileSystemDeleteEvent
slug: FileSystemDeleteEvent-class
---

针对文件系统对象删除操作的文件系统事件。

## 构造函数

### new

```dart
FileSystemDeleteEvent(String path, bool isDirectory)
```

构造一个新的 [FileSystemDeleteEvent]。

## 实例属性

### isDirectory

无 setter
该文件系统对象是否为目录。

对于 [FileSystemDeleteEvent]，该值始终为 `false`。
