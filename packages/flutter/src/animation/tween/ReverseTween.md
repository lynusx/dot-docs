---
title: ReverseTween
slug: ReverseTween-class
---

A [Tween] that evaluates its [parent] in reverse.

## 构造函数

### new

```dart
ReverseTween(Tween<T> parent)
```

Construct a [Tween] that evaluates its [parent] in reverse.

## 实例属性

### parent
This tween's value is the same as the parent's value evaluated in reverse.

This tween's [begin] is the parent's [end] and its [end] is the parent's [begin]. The [lerp] method returns `parent.lerp(1.0 - t)` and its [evaluate] method is similar.

