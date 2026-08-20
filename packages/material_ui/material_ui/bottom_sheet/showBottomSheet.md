---
title: showBottomSheet
slug: showBottomSheet-function
---

```dart
PersistentBottomSheetController showBottomSheet({
  required BuildContext context,
  required WidgetBuilder builder,
  Color? backgroundColor,
  double? elevation,
  ShapeBorder? shape,
  Clip? clipBehavior,
  BoxConstraints? constraints,
  bool? enableDrag,
  bool? showDragHandle,
  AnimationController? transitionAnimationController,
  AnimationStyle? sheetAnimationStyle,
})
```

Shows a Material Design bottom sheet in the nearest [Scaffold] ancestor. To show a persistent bottom sheet, use the [Scaffold.bottomSheet].

Returns a controller that can be used to close and otherwise manipulate the bottom sheet.

The optional [backgroundColor], [elevation], [shape], [clipBehavior], [constraints] and [transitionAnimationController] parameters can be passed in to customize the appearance and behavior of persistent bottom sheets (see the documentation for these on [BottomSheet] for more details).

The [enableDrag] parameter specifies whether the bottom sheet can be dragged up and down and dismissed by swiping downwards.

The [sheetAnimationStyle] parameter is used to override the bottom sheet animation duration and reverse animation duration.

If [AnimationStyle.duration] is provided, it will be used to override the bottom sheet animation duration in the underlying [BottomSheet.createAnimationController].

If [AnimationStyle.reverseDuration] is provided, it will be used to override the bottom sheet reverse animation duration in the underlying [BottomSheet.createAnimationController].

To disable the bottom sheet animation, use [AnimationStyle.noAnimation].

<callout-box>

This sample showcases how to override the [showBottomSheet] animation duration and reverse animation duration using [AnimationStyle].

{@macro material_ui.dartpad_guide}

{@example /example/lib/bottom_sheet/show_bottom_sheet.0.dart#body}

</callout-box>

To rebuild the bottom sheet (e.g. if it is stateful), call [PersistentBottomSheetController.setState] on the controller returned by this method.

The new bottom sheet becomes a [LocalHistoryEntry] for the enclosing [ModalRoute] and a back button is added to the app bar of the [Scaffold] that closes the bottom sheet.

To create a persistent bottom sheet that is not a [LocalHistoryEntry] and does not add a back button to the enclosing Scaffold's app bar, use the [Scaffold.bottomSheet] constructor parameter.

A closely related widget is a modal bottom sheet, which is an alternative to a menu or a dialog and prevents the user from interacting with the rest of the app. Modal bottom sheets can be created and displayed with the [showModalBottomSheet] function.

The `context` argument is used to look up the [Scaffold] for the bottom sheet. It is only used when the method is called. Its corresponding widget can be safely removed from the tree before the bottom sheet is closed.

See also:

- [BottomSheet], which becomes the parent of the widget returned by the `builder`.
- [showModalBottomSheet], which can be used to display a modal bottom sheet.
- [Scaffold.of], for information about how to obtain the [BuildContext].
- The Material 2 spec at <https://m2.material.io/components/sheets-bottom>.
- The Material 3 spec at <https://m3.material.io/components/bottom-sheets/overview>.
- [AnimationStyle], which is used to override the bottom sheet animation duration and reverse animation duration.
