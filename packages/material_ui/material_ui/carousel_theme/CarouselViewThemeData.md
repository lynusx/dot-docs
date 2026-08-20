---
title: CarouselViewThemeData
slug: CarouselViewThemeData-class
---

Defines default property values for descendant [CarouselView] widgets.

Descendant widgets obtain the current [CarouselViewThemeData] object using [CarouselViewTheme.of]. Instances of [CarouselViewThemeData] can be customized with [CarouselViewThemeData.copyWith].

Typically a [CarouselViewThemeData] is specified as part of the overall [Theme] with [ThemeData.carouselViewTheme].

All [CarouselViewThemeData] properties are `null` by default. When null, the [CarouselView] will provide its own defaults.

See also:

- [CarouselViewTheme], an [InheritedWidget] that propagates the theme to its descendants.
- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const CarouselViewThemeData({
  double? elevation,
  Color? backgroundColor,
  WidgetStateProperty<Color?>? overlayColor,
  OutlinedBorder? shape,
  EdgeInsets? padding,
  Clip? itemClipBehavior,
})
```

Creates a theme that can be used for [ThemeData.carouselViewTheme].

## 静态方法

### lerp

```dart
CarouselViewThemeData lerp(
  CarouselViewThemeData? a,
  CarouselViewThemeData? b,
  double t,
)
```

Linearly interpolate between two carousel themes.

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

The background color for each carousel item.

Overrides the default value for [CarouselView.backgroundColor].

### elevation

The z-coordinate of each carousel item.

This controls the size of the shadow below the carousel.

Overrides the default value for [CarouselView.elevation].

### itemClipBehavior

The clip behavior for each carousel item.

The item content will be clipped (or not) according to this option. Refer to the [Clip] enum for more details on the different clip options.

Overrides the default value for [CarouselView.itemClipBehavior].

### overlayColor

The highlight color to indicate the carousel items are in pressed, hovered or focused states.

Overrides the default value for [CarouselView.overlayColor].

### padding

The amount of space to surround each carousel item with.

Overrides the default value for [CarouselView.padding].

### shape

The shape of the carousel item's [Material].

Overrides the default value for [CarouselView.shape].

## 实例方法

### copyWith

```dart
CarouselViewThemeData copyWith({
  Color? backgroundColor,
  double? elevation,
  OutlinedBorder? shape,
  WidgetStateProperty<Color?>? overlayColor,
  EdgeInsets? padding,
  Clip? itemClipBehavior,
})
```

Creates a copy of this object with the given fields replaced with the new values.
