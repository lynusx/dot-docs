---
title: ModalBottomSheetRoute
slug: ModalBottomSheetRoute-class
---

A route that represents a Material Design modal bottom sheet.

{@template flutter.material.ModalBottomSheetRoute}
A modal bottom sheet is an alternative to a menu or a dialog and prevents the user from interacting with the rest of the app.

A closely related widget is a persistent bottom sheet, which shows information that supplements the primary content of the app without preventing the user from interacting with the app. Persistent bottom sheets can be created and displayed with the [showBottomSheet] function or the [ScaffoldState.showBottomSheet] method.

The [isScrollControlled] parameter specifies whether this is a route for a bottom sheet that will utilize [DraggableScrollableSheet]. Consider setting this parameter to true if this bottom sheet has a scrollable child, such as a [ListView] or a [GridView], to have the bottom sheet be draggable.

The [isDismissible] parameter specifies whether the bottom sheet will be dismissed when user taps on the scrim.

The [enableDrag] parameter specifies whether the bottom sheet can be dragged up and down and dismissed by swiping downwards.

The [useSafeArea] parameter specifies whether the sheet will avoid system intrusions on the top, left, and right. If false, no [SafeArea] is added; and [MediaQuery.removePadding] is applied to the top, so that system intrusions at the top will not be avoided by a [SafeArea] inside the bottom sheet either. Defaults to false.

The optional [backgroundColor], [elevation], [shape], [clipBehavior], [constraints] and [transitionAnimationController] parameters can be passed in to customize the appearance and behavior of modal bottom sheets (see the documentation for these on [BottomSheet] for more details).

The [transitionAnimationController] controls the bottom sheet's entrance and exit animations. It's up to the owner of the controller to call [AnimationController.dispose] when the controller is no longer needed.

The optional `settings` parameter sets the [RouteSettings] of the modal bottom sheet sheet. This is particularly useful in the case that a user wants to observe [PopupRoute]s within a [NavigatorObserver].
{@endtemplate}

{@macro flutter.widgets.RawDialogRoute}

See also:

- [showModalBottomSheet], which is a way to display a ModalBottomSheetRoute.
- [BottomSheet], which becomes the parent of the widget returned by the function passed as the `builder` argument to [showModalBottomSheet].
- [showBottomSheet] and [ScaffoldState.showBottomSheet], for showing non-modal bottom sheets.
- [DraggableScrollableSheet], creates a bottom sheet that grows and then becomes scrollable once it reaches its maximum size.
- [DisplayFeatureSubScreen], which documents the specifics of how [DisplayFeature]s can split the screen into sub-screens.
- The Material 2 spec at <https://m2.material.io/components/sheets-bottom>.
- The Material 3 spec at <https://m3.material.io/components/bottom-sheets/overview>.

## 构造函数

### new

```dart
ModalBottomSheetRoute({
  required WidgetBuilder builder,
  CapturedThemes? capturedThemes,
  String? barrierLabel,
  String? barrierOnTapHint,
  Color? backgroundColor,
  double? elevation,
  ShapeBorder? shape,
  Clip? clipBehavior,
  BoxConstraints? constraints,
  Color? modalBarrierColor,
  bool isDismissible = true,
  bool enableDrag = true,
  bool? showDragHandle,
  required bool isScrollControlled,
  double scrollControlDisabledMaxHeightRatio =
      _kDefaultScrollControlDisabledMaxHeightRatio,
  RouteSettings? settings,
  bool? requestFocus,
  AnimationController? transitionAnimationController,
  Offset? anchorPoint,
  bool useSafeArea = false,
  AnimationStyle? sheetAnimationStyle,
})
```

A modal bottom sheet route.

## 实例属性

### anchorPoint

{@macro flutter.widgets.DisplayFeatureSubScreen.anchorPoint}

### backgroundColor

The bottom sheet's background color.

Defines the bottom sheet's [Material.color].

If this property is not provided, it falls back to [Material]'s default.

### barrierOnTapHint

{@template flutter.material.ModalBottomSheetRoute.barrierOnTapHint}
The semantic hint text that informs users what will happen if they tap on the widget. Announced in the format of 'Double tap to ...'.

If the field is null, the default hint will be used, which results in announcement of 'Double tap to activate'.
{@endtemplate}

See also:

- [barrierDismissible], which controls the behavior of the barrier when tapped.
- [ModalBarrier], which uses this field as onTapHint when it has an onTap action.

### builder

A builder for the contents of the sheet.

The bottom sheet will wrap the widget produced by this builder in a [Material] widget.

### capturedThemes

Stores a list of captured [InheritedTheme]s that are wrapped around the bottom sheet.

Consider setting this attribute when the [ModalBottomSheetRoute] is created through [Navigator.push] and its friends.

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

Defines the bottom sheet's [Material.clipBehavior].

Use this property to enable clipping of content when the bottom sheet has a custom [shape] and the content can extend past this shape. For example, a bottom sheet with rounded corners and an edge-to-edge [Image] at the top.

If this property is null, the [BottomSheetThemeData.clipBehavior] of [ThemeData.bottomSheetTheme] is used. If that's null, the behavior defaults to [Clip.none] will be [Clip.none].

### constraints

Defines minimum and maximum sizes for a [BottomSheet].

If null, the ambient [ThemeData.bottomSheetTheme]'s [BottomSheetThemeData.constraints] will be used. If that is null and [ThemeData.useMaterial3] is true, then the bottom sheet will have a max width of 640dp. If [ThemeData.useMaterial3] is false, then the bottom sheet's size will be constrained by its parent (usually a [Scaffold]). In this case, consider limiting the width by setting smaller constraints for large screens.

If constraints are specified (either in this property or in the theme), the bottom sheet will be aligned to the bottom-center of the available space. Otherwise, no alignment is applied.

### elevation

The z-coordinate at which to place this material relative to its parent.

This controls the size of the shadow below the material.

Defaults to 0, must not be negative.

### enableDrag

Specifies whether the bottom sheet can be dragged up and down and dismissed by swiping downwards.

If true, the bottom sheet can be dragged up and down and dismissed by swiping downwards.

This applies to the content below the drag handle, if showDragHandle is true.

Defaults is true.

### isDismissible

Specifies whether the bottom sheet will be dismissed when user taps on the scrim.

If true, the bottom sheet will be dismissed when user taps on the scrim.

Defaults to true.

### isScrollControlled

Specifies whether this is a route for a bottom sheet that will utilize [DraggableScrollableSheet].

Consider setting this parameter to true if this bottom sheet has a scrollable child, such as a [ListView] or a [GridView], to have the bottom sheet be draggable.

### modalBarrierColor

Specifies the color of the modal barrier that darkens everything below the bottom sheet.

Defaults to `Colors.black54` if not provided.

### scrollControlDisabledMaxHeightRatio

The max height constraint ratio for the bottom sheet when [isScrollControlled] is set to false, no ratio will be applied when [isScrollControlled] is set to true.

Defaults to 9 / 16.

### shape

The shape of the bottom sheet.

Defines the bottom sheet's [Material.shape].

If this property is not provided, it falls back to [Material]'s default.

### sheetAnimationStyle

Used to override the modal bottom sheet animation duration and reverse animation duration.

If [AnimationStyle.duration] is provided, it will be used to override the modal bottom sheet animation duration in the underlying [BottomSheet.createAnimationController].

If [AnimationStyle.reverseDuration] is provided, it will be used to override the modal bottom sheet reverse animation duration in the underlying [BottomSheet.createAnimationController].

To disable the modal bottom sheet animation, use [AnimationStyle.noAnimation].

### showDragHandle

Specifies whether a drag handle is shown.

The drag handle appears at the top of the bottom sheet. The default color is [ColorScheme.onSurfaceVariant] with an opacity of 0.4 and can be customized using dragHandleColor. The default size is `Size(32,4)` and can be customized with dragHandleSize.

If null, then the value of [BottomSheetThemeData.showDragHandle] is used. If that is also null, defaults to false.

### transitionAnimationController

The animation controller that controls the bottom sheet's entrance and exit animations.

The BottomSheet widget will manipulate the position of this animation, it is not just a passive observer.

### useSafeArea

Whether to avoid system intrusions on the top, left, and right.

If true, a [SafeArea] is inserted to keep the bottom sheet away from system intrusions at the top, left, and right sides of the screen.

If false, the bottom sheet will extend through any system intrusions at the top, left, and right.

If false, then moreover [MediaQuery.removePadding] will be used to remove top padding, so that a [SafeArea] widget inside the bottom sheet will have no effect at the top edge. If this is undesired, consider setting [useSafeArea] to true. Alternatively, wrap the [SafeArea] in a [MediaQuery] that restates an ambient [MediaQueryData] from outside [builder].

In either case, the bottom sheet extends all the way to the bottom of the screen, including any system intrusions.

The default is false.
