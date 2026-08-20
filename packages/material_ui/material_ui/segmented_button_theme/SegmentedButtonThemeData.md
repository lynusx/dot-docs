---
title: SegmentedButtonThemeData
slug: SegmentedButtonThemeData-class
---

Overrides the default values of visual properties for descendant [SegmentedButton] widgets.

Descendant widgets obtain the current [SegmentedButtonThemeData] object with [SegmentedButtonTheme.of]. Instances of [SegmentedButtonThemeData] can be customized with [SegmentedButtonThemeData.copyWith].

Typically a [SegmentedButtonThemeData] is specified as part of the overall [Theme] with [ThemeData.segmentedButtonTheme].

All [SegmentedButtonThemeData] properties are null by default. When null, the [SegmentedButton] computes its own default values, typically based on the overall theme's [ThemeData.colorScheme], [ThemeData.textTheme], and [ThemeData.iconTheme].

## 构造函数

### new

```dart
const SegmentedButtonThemeData({ButtonStyle? style, Widget? selectedIcon})
```

Creates a [SegmentedButtonThemeData] that can be used to override default properties in a [SegmentedButtonTheme] widget.

## 静态方法

### lerp

```dart
SegmentedButtonThemeData lerp(
  SegmentedButtonThemeData? a,
  SegmentedButtonThemeData? b,
  double t,
)
```

Linearly interpolates between two segmented button themes.

## 实例属性

### selectedIcon

Override for [SegmentedButton.selectedIcon] property.

If non-null, then [selectedIcon] will be used instead of default value for [SegmentedButton.selectedIcon].

### style

Overrides the [SegmentedButton]'s default style.

Non-null properties or non-null resolved [WidgetStateProperty] values override the default values used by [SegmentedButton].

If [style] is null, then this theme doesn't override anything.

If [ButtonStyle.side] is provided, [WidgetStateProperty.resolve] is used for the following [WidgetState]s:

- [WidgetState.focused].
- [WidgetState.hovered].
- [WidgetState.disabled].
- [WidgetState.selected].

## 实例方法

### copyWith

```dart
SegmentedButtonThemeData copyWith({
  ButtonStyle? style,
  Widget? selectedIcon,
})
```

Creates a copy of this object with the given fields replaced with the new values.
