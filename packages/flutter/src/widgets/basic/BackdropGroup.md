---
title: BackdropGroup
slug: BackdropGroup-class
---

A widget that establishes a shared backdrop layer for all child [BackdropFilter] widgets that opt into using it.

Sharing a backdrop filter layer will improve the performance of multiple backdrop filters. To opt into using a shared [BackdropGroup], the special [BackdropFilter.grouped] constructor must be used.

## 构造函数

### new

```dart
BackdropGroup({Key? key, required Widget child, BackdropKey? backdropKey})
```

Create a new [BackdropGroup] widget.

## 静态方法

### of

```dart
BackdropGroup? of(BuildContext context)
```

Look up the nearest [BackdropGroup], or `null` if there is not one.

## 实例属性

### backdropKey
The backdrop key this backdrop group will use with shared child layers.

