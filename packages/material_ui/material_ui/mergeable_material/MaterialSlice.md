---
title: MaterialSlice
slug: MaterialSlice-class
---

A class that can be used as a child to [MergeableMaterial]. It is a slice of [Material] that animates merging with other slices.

All [MaterialSlice] objects need a [LocalKey].

## 构造函数

### new

```dart
const MaterialSlice({
  required LocalKey key,
  required Widget child,
  Color? color,
})
```

Creates a slice of [Material] that's mergeable within a [MergeableMaterial].

## 实例属性

### child

The contents of this slice.

{@macro flutter.widgets.ProxyWidget.child}

### color

Defines the color for the slice.

By default, the value of [color] is [ThemeData.cardColor].
