---
title: showModalBottomSheet
slug: showModalBottomSheet-function
---

```dart
Future<T?> showModalBottomSheet({
  required BuildContext context,
  required WidgetBuilder builder,
  Color? backgroundColor,
  String? barrierLabel,
  double? elevation,
  ShapeBorder? shape,
  Clip? clipBehavior,
  BoxConstraints? constraints,
  Color? barrierColor,
  bool isScrollControlled = false,
  double scrollControlDisabledMaxHeightRatio =
      _kDefaultScrollControlDisabledMaxHeightRatio,
  bool useRootNavigator = false,
  bool isDismissible = true,
  bool enableDrag = true,
  bool? showDragHandle,
  bool useSafeArea = false,
  RouteSettings? routeSettings,
  AnimationController? transitionAnimationController,
  Offset? anchorPoint,
  AnimationStyle? sheetAnimationStyle,
  bool? requestFocus,
})
```

Shows a modal Material Design bottom sheet.

{@macro material_ui.ModalBottomSheetRoute}

{@macro flutter.widgets.RawDialogRoute}

The `context` argument is used to look up the [Navigator] and [Theme] for the bottom sheet. It is only used when the method is called. Its corresponding widget can be safely removed from the tree before the bottom sheet is closed.

The `useRootNavigator` parameter ensures that the root navigator is used to display the [BottomSheet] when set to `true`. This is useful in the case that a modal [BottomSheet] needs to be displayed above all other content but the caller is inside another [Navigator].

Returns a `Future` that resolves to the value (if any) that was passed to [Navigator.pop] when the modal bottom sheet was closed.

The 'barrierLabel' parameter can be used to set a custom barrier label. Will default to [MaterialLocalizations.modalBarrierDismissLabel] of context if not set.

<callout-box>

This example demonstrates how to use [showModalBottomSheet] to display a bottom sheet that obscures the content behind it when a user taps a button. It also demonstrates how to close the bottom sheet using the [Navigator] when a user taps on a button inside the bottom sheet.

{@macro material_ui.dartpad_guide}

{@example /example/lib/bottom_sheet/show_modal_bottom_sheet.0.dart#body}

</callout-box>

<callout-box>

This sample shows the creation of [showModalBottomSheet], as described in: https://m3.material.io/components/bottom-sheets/overview

{@macro material_ui.dartpad_guide}

{@example /example/lib/bottom_sheet/show_modal_bottom_sheet.1.dart#body}

</callout-box>

The [sheetAnimationStyle] parameter is used to override the modal bottom sheet animation duration and reverse animation duration.

The [requestFocus] parameter is used to specify whether the bottom sheet should request focus when shown.
{@macro flutter.widgets.navigator.Route.requestFocus}

If [AnimationStyle.duration] is provided, it will be used to override the modal bottom sheet animation duration in the underlying [BottomSheet.createAnimationController].

If [AnimationStyle.reverseDuration] is provided, it will be used to override the modal bottom sheet reverse animation duration in the underlying [BottomSheet.createAnimationController].

To disable the bottom sheet animation, use [AnimationStyle.noAnimation].

<callout-box>

This sample showcases how to override the [showModalBottomSheet] animation duration and reverse animation duration using [AnimationStyle].

{@macro material_ui.dartpad_guide}

{@example /example/lib/bottom_sheet/show_modal_bottom_sheet.2.dart#body}

</callout-box>

See also:

- [BottomSheet], which becomes the parent of the widget returned by the function passed as the `builder` argument to [showModalBottomSheet].
- [showBottomSheet] and [ScaffoldState.showBottomSheet], for showing non-modal bottom sheets.
- [DraggableScrollableSheet], creates a bottom sheet that grows and then becomes scrollable once it reaches its maximum size.
- [DisplayFeatureSubScreen], which documents the specifics of how [DisplayFeature]s can split the screen into sub-screens.
- The Material 2 spec at <https://m2.material.io/components/sheets-bottom>.
- The Material 3 spec at <https://m3.material.io/components/bottom-sheets/overview>.
- [AnimationStyle], which is used to override the modal bottom sheet animation duration and reverse animation duration.
