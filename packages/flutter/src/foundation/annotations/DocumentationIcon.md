---
title: DocumentationIcon
slug: DocumentationIcon-class
---

一个类注解，用于提供代表该类的图像的 URL。

每个类应当只有一个 [DocumentationIcon]。

{@tool snippet}

```dart
/// Utility class for beginning a dream-sharing sequence.
/// ...documentation...
@Category(<String>['Military Technology', 'Experimental'])
@DocumentationIcon('https://docs.example.org/icons/top.png')
class DreamSharing {
  // ...code...
}
```

{@end-tool}

另请参阅：

- [Category]，帮助将该类归入索引。
- [Summary]，用于提供一行描述，覆盖内联文档自身的描述。

## 构造函数

### new

```dart
const DocumentationIcon(String url)
```

创建一个注解，用于提供描述某个类的图像的 URL。

## 实例属性

### url

代表被注解类的图像的 URL。
