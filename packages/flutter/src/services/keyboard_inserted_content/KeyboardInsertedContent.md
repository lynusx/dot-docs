---
title: KeyboardInsertedContent
slug: KeyboardInsertedContent-class
---

A class representing rich content (such as a PNG image) inserted via the system input method.

The following data is represented in this class:
- MIME Type
- Bytes
- URI

## 构造函数

### new

```dart
const KeyboardInsertedContent({
  required String mimeType,
  required String uri,
  Uint8List? data,
})
```

Creates an object to represent content that is inserted from the virtual keyboard.

The mime type and URI will always be provided, but the bytedata may be null.

### fromJson

```dart
KeyboardInsertedContent.fromJson(Map<String, dynamic> metadata)
```

Converts JSON received from the Flutter Engine into the Dart class.

## 实例属性

### data
The bytedata of the inserted content.

### hasData
no setter
Convenience getter to check if bytedata is available for the inserted content.

### mimeType
The mime type of the inserted content.

### uri
The URI (location) of the inserted content, usually a "content://" URI.

