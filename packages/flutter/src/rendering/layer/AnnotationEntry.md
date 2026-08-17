---
title: AnnotationEntry
slug: AnnotationEntry-class
---

为在图层树中找到的某个标注收集的信息。

另请参阅：

- [Layer.findAnnotations]，它会创建并使用此类的对象。

## 构造函数

### new

```dart
const AnnotationEntry({required T annotation, required Offset localPosition})
```

通过提供对象及相关信息，创建一个已找到标注的条目。

## 实例属性

### annotation

被找到的标注对象。

### localPosition

以该标注对象的本地坐标空间描述的目标位置。
