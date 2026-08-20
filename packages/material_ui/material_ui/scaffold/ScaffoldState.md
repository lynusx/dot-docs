---
title: ScaffoldState
slug: ScaffoldState-class
---

State for a [Scaffold].

Can display [BottomSheet]s. Retrieve a [ScaffoldState] from the current [BuildContext] using [Scaffold.of].

## 实例属性

### appBarMaxHeight

no setter
The max height the [Scaffold.appBar] uses.

This is based on the appBar preferred height plus the top padding.

### hasAppBar

no setter
Whether this scaffold has a non-null [Scaffold.appBar].

### hasDrawer

no setter
Whether this scaffold has a non-null [Scaffold.drawer].

### hasEndDrawer

no setter
Whether this scaffold has a non-null [Scaffold.endDrawer].

### hasFloatingActionButton

no setter
Whether this scaffold has a non-null [Scaffold.floatingActionButton].

### isDrawerBarrierDismissible

no setter
Whether the [Scaffold.drawerBarrierDismissible] flag is set.

### isDrawerOpen

no setter
Whether the [Scaffold.drawer] is opened.

See also:

- [ScaffoldState.openDrawer], which opens the [Scaffold.drawer] of a [Scaffold].

### isEndDrawerOpen

no setter
Whether the [Scaffold.endDrawer] is opened.

See also:

- [ScaffoldState.openEndDrawer], which opens the [Scaffold.endDrawer] of a [Scaffold].

## 实例方法

### closeDrawer

```dart
void closeDrawer()
```

Closes [Scaffold.drawer] if it is currently opened.

See [Scaffold.of] for information about how to obtain the [ScaffoldState].

### closeEndDrawer

```dart
void closeEndDrawer()
```

Closes [Scaffold.endDrawer] if it is currently opened.

See [Scaffold.of] for information about how to obtain the [ScaffoldState].

### openDrawer

```dart
void openDrawer()
```

Opens the [Drawer] (if any).

If the scaffold has a non-null [Scaffold.drawer], this function will cause the drawer to begin its entrance animation.

Normally this is not needed since the [Scaffold] automatically shows an appropriate [IconButton], and handles the edge-swipe gesture, to show the drawer.

To close the drawer, use either [ScaffoldState.closeDrawer] or [Navigator.pop].

See [Scaffold.of] for information about how to obtain the [ScaffoldState].

### openEndDrawer

```dart
void openEndDrawer()
```

Opens the end side [Drawer] (if any).

If the scaffold has a non-null [Scaffold.endDrawer], this function will cause the end side drawer to begin its entrance animation.

Normally this is not needed since the [Scaffold] automatically shows an appropriate [IconButton], and handles the edge-swipe gesture, to show the drawer.

To close the drawer, use either [ScaffoldState.closeEndDrawer] or [Navigator.pop].

See [Scaffold.of] for information about how to obtain the [ScaffoldState].

### showBodyScrim

```dart
void showBodyScrim(bool value, double animationValue)
```

Updates the state of the body scrim.

This method is used to show or hide the body scrim and to set the animation value.

### showBottomSheet

```dart
PersistentBottomSheetController showBottomSheet(
  WidgetBuilder builder, {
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

Shows a Material Design bottom sheet in the nearest [Scaffold]. To show a persistent bottom sheet, use the [Scaffold.bottomSheet].

Returns a controller that can be used to close and otherwise manipulate the bottom sheet.

To rebuild the bottom sheet (e.g. if it is stateful), call [PersistentBottomSheetController.setState] on the controller returned by this method.

The new bottom sheet becomes a [LocalHistoryEntry] for the enclosing [ModalRoute] and a back button is added to the app bar of the [Scaffold] that closes the bottom sheet.

The [transitionAnimationController] controls the bottom sheet's entrance and exit animations. It's up to the owner of the controller to call [AnimationController.dispose] when the controller is no longer needed.

To create a persistent bottom sheet that is not a [LocalHistoryEntry] and does not add a back button to the enclosing Scaffold's app bar, use the [Scaffold.bottomSheet] constructor parameter.

A persistent bottom sheet shows information that supplements the primary content of the app. A persistent bottom sheet remains visible even when the user interacts with other parts of the app.

A closely related widget is a modal bottom sheet, which is an alternative to a menu or a dialog and prevents the user from interacting with the rest of the app. Modal bottom sheets can be created and displayed with the [showModalBottomSheet] function.

<callout-box>

This example demonstrates how to use [showBottomSheet] to display a bottom sheet when a user taps a button. It also demonstrates how to close a bottom sheet using the Navigator.

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold_state.show_bottom_sheet.0.dart#body}

</callout-box>

The [sheetAnimationStyle] parameter is used to override the bottom sheet animation duration and reverse animation duration.

If [AnimationStyle.duration] is provided, it will be used to override the bottom sheet animation duration in the underlying [BottomSheet.createAnimationController].

If [AnimationStyle.reverseDuration] is provided, it will be used to override the bottom sheet reverse animation duration in the underlying [BottomSheet.createAnimationController].

To disable the bottom sheet animation, use [AnimationStyle.noAnimation].

<callout-box>

This sample showcases how to override the [showBottomSheet] animation duration and reverse animation duration using [AnimationStyle].

{@macro material_ui.dartpad_guide}

{@example /example/lib/scaffold/scaffold_state.show_bottom_sheet.1.dart#body}

</callout-box>

See also:

- [BottomSheet], which becomes the parent of the widget returned by the `builder`.
- [showBottomSheet], which calls this method given a [BuildContext].
- [showModalBottomSheet], which can be used to display a modal bottom sheet.
- [Scaffold.of], for information about how to obtain the [ScaffoldState].
- The Material 2 spec at <https://m2.material.io/components/sheets-bottom>.
- The Material 3 spec at <https://m3.material.io/components/bottom-sheets/overview>.
- [AnimationStyle], which is used to override the modal bottom sheet animation duration and reverse animation duration.
