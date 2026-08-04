---
title: ThemeExtension
slug: ThemeExtension-class
---

An interface that defines custom additions to a [ThemeData] object.

{@youtube 560 315 https://www.youtube.com/watch?v=8-szcYzFVao}

Typically used for custom colors. To use, subclass [ThemeExtension], define a number of fields (e.g. [Color]s), and implement the [copyWith] and [lerp] methods. The latter will ensure smooth transitions of properties when switching themes.

{@tool dartpad}
This sample shows how to create and use a subclass of [ThemeExtension] that defines two colors.

** See code in examples/api/lib/material/theme/theme_extension.1.dart **
{@end-tool}

## 构造函数

### new

```dart
const ThemeExtension()
```

Enable const constructor for subclasses.

## 实例属性

### type
no setter
The extension's type.

## 实例方法

### copyWith

```dart
ThemeExtension<T> copyWith()
```

Creates a copy of this theme extension with the given fields replaced by the non-null parameter values.

### lerp

```dart
ThemeExtension<T> lerp(covariant ThemeExtension<T>? other, double t)
```

Linearly interpolate with another [ThemeExtension] object.

{@macro dart.ui.shadow.lerp}

