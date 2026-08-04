---
title: AnnotationEntry
slug: AnnotationEntry-class
---

Information collected for an annotation that is found in the layer tree.

See also:

- [Layer.findAnnotations], which create and use objects of this class.

## 构造函数

### new

```dart
const AnnotationEntry({required T annotation, required Offset localPosition})
```

Create an entry of found annotation by providing the object and related information.

## 实例属性

### annotation
The annotation object that is found.

### localPosition
The target location described by the local coordinate space of the annotation object.

