---
title: TextDecoration
slug: TextDecoration-class
---

A linear decoration to draw near the text.

## 构造函数

### combine

```dart
TextDecoration.combine(List<TextDecoration> decorations)
```

Creates a decoration that paints the union of all the given decorations.

## 静态属性

### lineThrough
Draw a line through each line of text

### none
Do not draw a decoration

### overline
Draw a line above each line of text

### underline
Draw a line underneath each line of text

## 实例属性

### maskValue
no setter
The bit mask value that represents this decoration.

## 实例方法

### contains

```dart
bool contains(TextDecoration other)
```

Whether this decoration will paint at least as much decoration as the given decoration.

