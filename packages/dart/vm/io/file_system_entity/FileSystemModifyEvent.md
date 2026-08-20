---
title: FileSystemModifyEvent
slug: FileSystemModifyEvent-class
---

文件系统对象被修改时触发的文件系统事件。

## 构造函数

### new

```dart
FileSystemModifyEvent(String path, bool isDirectory, bool contentChanged)
```

构造一个新的 [FileSystemModifyEvent]。

## 实例属性

### contentChanged

如果发生变化的是内容而不仅仅是属性，[contentChanged] 为 `true`。
