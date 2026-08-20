---
title: CarouselViewTheme
slug: CarouselViewTheme-class
---

Applies a carousel theme to descendant [CarouselView] widgets.

Descendant widgets obtain the current theme's [CarouselViewThemeData] using [CarouselViewTheme.of]. When a widget uses [CarouselViewTheme.of], it is automatically rebuilt if the theme later changes.

A carousel theme can be specified as part of the overall Material theme using [ThemeData.carouselViewTheme].

See also:

- [CarouselViewThemeData], which describes the actual configuration of a carousel theme.
- [Theme], which controls the overall theme inheritance.

## 构造函数

### new

```dart
const CarouselViewTheme({
  super.key,
  required CarouselViewThemeData data,
  required super.child,
})
```

Creates a carousel theme that configures all descendant [CarouselView] widgets.

## 静态方法

### of

```dart
CarouselViewThemeData of(BuildContext context)
```

Returns the configuration [data] from the closest [CarouselViewTheme] ancestor.

If there is no ancestor, it returns [ThemeData.carouselViewTheme].

Typical usage is as follows:

```dart
CarouselViewThemeData theme = CarouselViewTheme.of(context);
```

## 实例属性

### data

The properties for descendant carousel widgets.

## 实例方法

### updateShouldNotify

```dart
bool updateShouldNotify(CarouselViewTheme oldWidget)
```

override
Returns true if the [data] fields of the two themes are different.

### wrap

```dart
Widget wrap(BuildContext context, Widget child)
```

override
Wraps the given [child] with a [CarouselViewTheme] containing the [data].
