---
title: FileSystemModifyEvent
slug: FileSystemModifyEvent-class
---

File system event for modifications of file system objects.

## 构造函数

### new

```dart
FileSystemModifyEvent(String path, bool isDirectory, bool contentChanged)
```

Constructs a new [FileSystemModifyEvent].

## 实例属性

### contentChanged
If the content was changed and not only the attributes, [contentChanged] is `true`.

