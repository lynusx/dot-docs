---
title: RenderIndexedSemantics
slug: RenderIndexedSemantics-class
---

A render objects that annotates semantics with an index.

Certain widgets will automatically provide a child index for building semantics. For example, the [ScrollView] uses the index of the first visible child semantics node to determine the [SemanticsConfiguration.scrollIndex].

See also:

- [CustomScrollView], for an explanation of scroll semantics.

## 构造函数

### new

```dart
RenderIndexedSemantics({RenderBox? child, required int index})
```

Creates a render object that annotates the child semantics with an index.

## 实例属性

### index
no setter
The index used to annotated child semantics.

