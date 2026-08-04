---
title: FileImage
slug: FileImage-class
---

Decodes the given [File] object as an image, associating it with the given scale.

The provider does not monitor the file for changes. If you expect the underlying data to change, you should call the [evict] method.

See also:

- [Image.file] for a shorthand of an [Image] widget backed by [FileImage].

## 构造函数

### new

```dart
const FileImage(File file, {double scale = 1.0})
```

Creates an object that decodes a [File] as an image.

## 实例属性

### file
The file to decode into an image.

### scale
The scale to place in the [ImageInfo] object of the image.

