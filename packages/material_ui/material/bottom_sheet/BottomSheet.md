---
title: BottomSheet
slug: BottomSheet-class
---

A Material Design bottom sheet.

There are two kinds of bottom sheets in Material Design:

- _Persistent_. A persistent bottom sheet shows information that supplements the primary content of the app. A persistent bottom sheet remains visible even when the user interacts with other parts of the app. Persistent bottom sheets can be created and displayed with the [ScaffoldState.showBottomSheet] function or by specifying the [Scaffold.bottomSheet] constructor parameter.

- _Modal_. A modal bottom sheet is an alternative to a menu or a dialog and prevents the user from interacting with the rest of the app. Modal bottom sheets can be created and displayed with the [showModalBottomSheet] function.

The [BottomSheet] widget itself is rarely used directly. Instead, prefer to create a persistent bottom sheet with [ScaffoldState.showBottomSheet] or [Scaffold.bottomSheet], and a modal bottom sheet with [showModalBottomSheet].

See also:

- [showBottomSheet] and [ScaffoldState.showBottomSheet], for showing non-modal "persistent" bottom sheets.
- [showModalBottomSheet], which can be used to display a modal bottom sheet.
- [BottomSheetThemeData], which can be used to customize the default bottom sheet property values.
- The Material 2 spec at <https://m2.material.io/components/sheets-bottom>.
- The Material 3 spec at <https://m3.material.io/components/bottom-sheets/overview>.

## 构造函数

### new

```dart
const BottomSheet({
  Key? key,
  AnimationController? animationController,
  bool enableDrag = true,
  bool? showDragHandle,
  Color? dragHandleColor,
  Size? dragHandleSize,
  BottomSheetDragStartHandler? onDragStart,
  BottomSheetDragEndHandler? onDragEnd,
  Color? backgroundColor,
  Color? shadowColor,
  double? elevation,
  ShapeBorder? shape,
  Clip? clipBehavior,
  BoxConstraints? constraints,
  required VoidCallback onClosing,
  required WidgetBuilder builder,
})
```

Creates a bottom sheet.

Typically, bottom sheets are created implicitly by [ScaffoldState.showBottomSheet], for persistent bottom sheets, or by [showModalBottomSheet], for modal bottom sheets.

## 静态方法

### createAnimationController

```dart
AnimationController createAnimationController(
  TickerProvider vsync, {
  AnimationStyle? sheetAnimationStyle,
})
```

Creates an [AnimationController] suitable for a [BottomSheet.animationController].

This API is available as a convenience for a Material compliant bottom sheet animation. If alternative animation durations are required, a different animation controller could be provided.

## 实例属性

### animationController

The animation controller that controls the bottom sheet's entrance and exit animations.

The BottomSheet widget will manipulate the position of this animation, it is not just a passive observer.

### backgroundColor

The bottom sheet's background color.

Defines the bottom sheet's [Material.color].

Defaults to null and falls back to [Material]'s default.

### builder

A builder for the contents of the sheet.

The bottom sheet will wrap the widget produced by this builder in a [Material] widget.

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

Defines the bottom sheet's [Material.clipBehavior].

Use this property to enable clipping of content when the bottom sheet has a custom [shape] and the content can extend past this shape. For example, a bottom sheet with rounded corners and an edge-to-edge [Image] at the top.

If this property is null then [BottomSheetThemeData.clipBehavior] of [ThemeData.bottomSheetTheme] is used. If that's null then the behavior will be [Clip.none].

### constraints

Defines minimum and maximum sizes for a [BottomSheet].

If null, then the ambient [ThemeData.bottomSheetTheme]'s [BottomSheetThemeData.constraints] will be used. If that is null and [ThemeData.useMaterial3] is true, then the bottom sheet will have a max width of 640dp. If [ThemeData.useMaterial3] is false, then the bottom sheet's size will be constrained by its parent (usually a [Scaffold]). In this case, consider limiting the width by setting smaller constraints for large screens.

If constraints are specified (either in this property or in the theme), the bottom sheet will be aligned to the bottom-center of the available space. Otherwise, no alignment is applied.

### dragHandleColor

The bottom sheet drag handle's color.

Defaults to [BottomSheetThemeData.dragHandleColor]. If that is also null, defaults to [ColorScheme.onSurfaceVariant].

### dragHandleSize

Defaults to [BottomSheetThemeData.dragHandleSize]. If that is also null, defaults to Size(32, 4).

### elevation

The z-coordinate at which to place this material relative to its parent.

This controls the size of the shadow below the material.

Defaults to 0. The value is non-negative.

### enableDrag

If true, the bottom sheet can be dragged up and down and dismissed by swiping downwards.

If [showDragHandle] is true, this only applies to the content below the drag handle, because the drag handle is always draggable.

Default is true.

If this is true, the [animationController] must not be null. Use [BottomSheet.createAnimationController] to create one, or provide another AnimationController.

### onClosing

Called when the bottom sheet begins to close.

A bottom sheet might be prevented from closing (e.g., by user interaction) even after this callback is called. For this reason, this callback might be call multiple times for a given bottom sheet.

### onDragEnd

Called when the user stops dragging the bottom sheet, if [enableDrag] is true.

Would typically be used to reset the bottom sheet animation curve, so that it animates non-linearly. Called before [onClosing] if the bottom sheet is closing.

### onDragStart

Called when the user begins dragging the bottom sheet vertically, if [enableDrag] is true.

Would typically be used to change the bottom sheet animation curve so that it tracks the user's finger accurately.

### shadowColor

The color of the shadow below the sheet.

If this property is null, then [BottomSheetThemeData.shadowColor] of [ThemeData.bottomSheetTheme] is used. If that is also null, the default value is transparent.

See also:

- [elevation], which defines the size of the shadow below the sheet.
- [shape], which defines the shape of the sheet and its shadow.

### shape

The shape of the bottom sheet.

Defines the bottom sheet's [Material.shape].

Defaults to null and falls back to [Material]'s default.

### showDragHandle

Specifies whether a drag handle is shown.

The drag handle appears at the top of the bottom sheet. The default color is [ColorScheme.onSurfaceVariant] with an opacity of 0.4 and can be customized using [dragHandleColor]. The default size is `Size(32,4)` and can be customized with [dragHandleSize].

If null, then the value of [BottomSheetThemeData.showDragHandle] is used. If that is also null, defaults to false.

If this is true, the [animationController] must not be null. Use [BottomSheet.createAnimationController] to create one, or provide another AnimationController.
