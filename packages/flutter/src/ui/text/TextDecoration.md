---
title: TextDecoration
slug: TextDecoration-class
---

在文本附近绘制的一种线性装饰。

## 构造函数

### combine

```dart
TextDecoration.combine(List<TextDecoration> decorations)
```

创建一个绘制所有给定装饰之并集的装饰。

## 静态属性

### lineThrough

在每行文本中间画一条穿过线

### none

不绘制任何装饰

### overline

在每行文本上方画一条线

### underline

在每行文本下方画一条线

## 实例属性

### maskValue

无设置器（no setter）
表示此装饰的位掩码值。

## 实例方法

### contains

```dart
bool contains(TextDecoration other)
```

此装饰绘制的内容是否至少涵盖给定装饰绘制的内容。
