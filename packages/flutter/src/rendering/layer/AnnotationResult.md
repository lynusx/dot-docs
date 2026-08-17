---
title: AnnotationResult
slug: AnnotationResult-class
---

为在图层树中找到的一系列标注收集的信息。

另请参阅：

- [AnnotationEntry]，是此类的成员。
- [Layer.findAllAnnotations] 和 [Layer.findAnnotations]，它们会创建并使用此类的对象。

## 实例属性

### annotations

no setter
一个不可修改的、记录了标注的列表。

第一个条目是最具体的，通常是位于树叶子节点的那个。

它与 [entries] 类似，但不包含其他信息。

### entries

no setter
一个不可修改的、记录了 [AnnotationEntry] 对象的列表。

第一个条目是最具体的，通常是位于树叶子节点的那个。

## 实例方法

### add

```dart
void add(AnnotationEntry<T> entry)
```

在结果末尾添加一个新条目。

通常应按从最具体到最不具体的顺序添加条目，一般是在自下而上遍历树的过程中完成的。
