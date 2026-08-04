---
title: AnnotationResult
slug: AnnotationResult-class
---

Information collected about a list of annotations that are found in the layer tree.

See also:

- [AnnotationEntry], which are members of this class.
- [Layer.findAllAnnotations], and [Layer.findAnnotations], which create and use an object of this class.

## 实例属性

### annotations
no setter
An unmodifiable list of annotations recorded.

The first entry is the most specific, typically the one at the leaf of tree.

It is similar to [entries] but does not contain other information.

### entries
no setter
An unmodifiable list of [AnnotationEntry] objects recorded.

The first entry is the most specific, typically the one at the leaf of tree.

## 实例方法

### add

```dart
void add(AnnotationEntry<T> entry)
```

Add a new entry to the end of the result.

Usually, entries should be added in order from most specific to least specific, typically during an upward walk of the tree.

