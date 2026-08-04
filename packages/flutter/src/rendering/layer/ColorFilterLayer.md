---
title: ColorFilterLayer
slug: ColorFilterLayer-class
---

A composite layer that applies a [ColorFilter] to its children.

## 构造函数

### new

```dart
ColorFilterLayer({ColorFilter? colorFilter})
```

Creates a layer that applies a [ColorFilter] to its children.

The [colorFilter] property must be non-null before the compositing phase of the pipeline.

## 实例属性

### colorFilter
no setter
The color filter to apply to children.

The scene must be explicitly recomposited after this property is changed (as described at [Layer]).

