---
title: FileSystemMoveEvent
slug: FileSystemMoveEvent-class
---

文件系统对象被移动时触发的文件系统事件。

## 构造函数

### new

```dart
FileSystemMoveEvent(String path, bool isDirectory, String? destination)
```

构造一个新的 [FileSystemMoveEvent]。

## 实例属性

### destination

被移动文件的目标路径。

如果底层实现无法识别被移动文件的目标位置，则该值为 `null`。

源路径可通过 [path] 获取。
