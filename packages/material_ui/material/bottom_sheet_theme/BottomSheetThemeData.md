---
title: BottomSheetThemeData
slug: BottomSheetThemeData-class
---

Defines default property values for [BottomSheet]'s [Material].

Descendant widgets obtain the current [BottomSheetThemeData] object using `Theme.of(context).bottomSheetTheme`. Instances of [BottomSheetThemeData] can be customized with [BottomSheetThemeData.copyWith].

Typically a [BottomSheetThemeData] is specified as part of the overall [Theme] with [ThemeData.bottomSheetTheme].

All [BottomSheetThemeData] properties are `null` by default. When null, the [BottomSheet] will provide its own defaults.

See also:

- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const BottomSheetThemeData({
  Color? backgroundColor,
  Color? surfaceTintColor,
  double? elevation,
  Color? modalBackgroundColor,
  Color? modalBarrierColor,
  Color? shadowColor,
  double? modalElevation,
  ShapeBorder? shape,
  bool? showDragHandle,
  Color? dragHandleColor,
  Size? dragHandleSize,
  Clip? clipBehavior,
  BoxConstraints? constraints,
})
```

Creates a theme that can be used for [ThemeData.bottomSheetTheme].

## 静态方法

### lerp

```dart
BottomSheetThemeData? lerp(
  BottomSheetThemeData? a,
  BottomSheetThemeData? b,
  double t,
)
```

Linearly interpolate between two bottom sheet themes.

If both arguments are null then null is returned.

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

Overrides the default value for [BottomSheet.backgroundColor].

If null, [BottomSheet] defaults to [Material]'s default.

### clipBehavior

Overrides the default value for [BottomSheet.clipBehavior].

If null, [BottomSheet] uses [Clip.none].

### constraints

Constrains the size of the [BottomSheet].

If null, the bottom sheet's size will be unconstrained.

### dragHandleColor

Overrides the default value for [BottomSheet.dragHandleColor].

### dragHandleSize

Overrides the default value for [BottomSheet.dragHandleSize].

### elevation

Overrides the default value for [BottomSheet.elevation].

{@macro flutter.material.material.elevation}

If null, [BottomSheet] defaults to 0.0.

### modalBackgroundColor

Value for [BottomSheet.backgroundColor] when the Bottom sheet is presented as a modal bottom sheet.

### modalBarrierColor

Overrides the default value for barrier color when the Bottom sheet is presented as a modal bottom sheet.

### modalElevation

Value for [BottomSheet.elevation] when the Bottom sheet is presented as a modal bottom sheet.

### shadowColor

Overrides the default value for [BottomSheet.shadowColor].

### shape

Overrides the default value for [BottomSheet.shape].

If null, no overriding shape is specified for [BottomSheet], so the [BottomSheet] is rectangular.

### showDragHandle

Overrides the default value for [BottomSheet.showDragHandle].

### surfaceTintColor

Overrides the default value for surfaceTintColor.

If null, [BottomSheet] will not display an overlay color.

See [Material.surfaceTintColor] for more details.

## 实例方法

### copyWith

```dart
BottomSheetThemeData copyWith({
  Color? backgroundColor,
  Color? surfaceTintColor,
  double? elevation,
  Color? modalBackgroundColor,
  Color? modalBarrierColor,
  Color? shadowColor,
  double? modalElevation,
  ShapeBorder? shape,
  bool? showDragHandle,
  Color? dragHandleColor,
  Size? dragHandleSize,
  Clip? clipBehavior,
  BoxConstraints? constraints,
})
```

Creates a copy of this object with the given fields replaced with the new values.
