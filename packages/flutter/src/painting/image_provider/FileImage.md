---
title: FileImage
slug: FileImage-class
---

将给定的 [File] 对象解码为图片，并将其与给定的缩放比例关联。

此提供者不会监视文件的变化。如果预期底层数据会发生变化，应调用 [evict] 方法。

另请参阅：

- [Image.file]，是由 [FileImage] 支持的 [Image] 组件的简写形式。

## 构造函数

### new

```dart
const FileImage(File file, {double scale = 1.0})
```

创建一个对象，用于将 [File] 解码为图片。

## 实例属性

### file

要解码为图片的文件。

### scale

该图片 [ImageInfo] 对象中使用的缩放比例。
</content>
