---
title: loadFontFromList
slug: loadFontFromList-function
---

```dart
Future<void> loadFontFromList(Uint8List list, {String? fontFamily})
```

从一个缓冲区加载字体，使其可用于渲染文本。

- `list`：包含字体文件的字节列表。
- `fontFamily`：在文本样式中用于标识此字体的族名。如果未提供，会从字体文件中提取族名。
