---
title: ThemeDataTween
slug: ThemeDataTween-class
---

An interpolation between two [ThemeData]s.

This class specializes the interpolation of [Tween<ThemeData>] to call the [ThemeData.lerp] method.

See [Tween] for a discussion on how to use interpolation objects.

## 构造函数

### new

```dart
ThemeDataTween({super.begin, super.end})
```

Creates a [ThemeData] tween.

The [begin] and [end] properties must be non-null before the tween is first used, but the arguments can be null if the values are going to be filled in later.
