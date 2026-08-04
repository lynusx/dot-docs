---
title: showDialog
slug: showDialog-function
---

```dart
Future<T?> showDialog({
  required BuildContext context,
  required WidgetBuilder builder,
  bool barrierDismissible = true,
  Color? barrierColor,
  String? barrierLabel,
  bool useSafeArea = true,
  bool useRootNavigator = true,
  RouteSettings? routeSettings,
  Offset? anchorPoint,
  TraversalEdgeBehavior? traversalEdgeBehavior,
  bool fullscreenDialog = false,
  bool? requestFocus,
  AnimationStyle? animationStyle,
})
```

Displays a Material dialog above the current contents of the app, with Material entrance and exit animations, modal barrier color, and modal barrier behavior (dialog is dismissible with a tap on the barrier).

{@macro flutter.widgets.showRawDialog.windowing}

This function takes a `builder` which typically builds a [Dialog] widget. Content below the dialog is dimmed with a [ModalBarrier]. The widget returned by the `builder` does not share a context with the location that [showDialog] is originally called from. Use a [StatefulBuilder] or a custom [StatefulWidget] if the dialog needs to update dynamically.

{@macro flutter.widgets.showRawDialog.context}

The `barrierDismissible` argument is used to indicate whether tapping on the barrier will dismiss the dialog. It is `true` by default and can not be `null`. If windowing is enabled via `flutter config --enable-windowing`,then this argument is ignored as dialogs are displayed in their own windows which do not have a modal barrier.

The `barrierColor` argument is used to specify the color of the modal barrier that darkens everything below the dialog. If `null` the `barrierColor` field from `DialogThemeData` is used. If that is `null` the default color `Colors.black54` is used. If windowing is enabled via `flutter config --enable-windowing`, then this  argument is ignored as dialogs are displayed in their own windows which do not have a modal barrier.

The `useSafeArea` argument is used to indicate if the dialog should only display in 'safe' areas of the screen not used by the operating system (see [SafeArea] for more details). It is `true` by default, which means the dialog will not overlap operating system areas. If it is set to `false` the dialog will only be constrained by the screen size. It can not be `null`.

{@macro flutter.widgets.showRawDialog.navigator}

{@macro flutter.widgets.showRawDialog.routeSettings}

If not null, the `traversalEdgeBehavior` argument specifies the transfer of focus beyond the first and the last items of the dialog route. By default, [TraversalEdgeBehavior.closedLoop] is used, because it's typical for dialogs to allow users to cycle through dialog widgets without leaving the dialog. If windowing is enabled via `flutter config --enable-windowing`, then this argument is ignored as dialogs are displayed in their own windows which manage focus traversal independently.

{@template flutter.material.dialog.requestFocus}
The `requestFocus` argument is used to specify whether the dialog should request focus when shown.
{@endtemplate}
{@macro flutter.widgets.navigator.Route.requestFocus}
If windowing is enabled via `flutter config --enable-windowing`, then this argument is ignored as dialogs are displayed in their own windows which are focused by the windowing system.

{@macro flutter.widgets.RawDialogRoute}

If the application has multiple [Navigator] objects, it may be necessary to call `Navigator.of(context, rootNavigator: true).pop(result)` to close the dialog rather than just `Navigator.pop(context, result)`.

Returns a [Future] that resolves to the value (if any) that was passed to [Navigator.pop] when the dialog was closed.

{@tool dartpad}
This sample demonstrates how to use [showDialog] to display a dialog box.

** See code in examples/api/lib/material/dialog/show_dialog.0.dart **
{@end-tool}

{@tool dartpad}
This sample shows the creation of [showDialog], as described in: https://m3.material.io/components/dialogs/overview

** See code in examples/api/lib/material/dialog/show_dialog.1.dart **
{@end-tool}

### State Restoration in Dialogs

Using this method will not enable state restoration for the dialog. In order to enable state restoration for a dialog, use [Navigator.restorablePush] or [Navigator.restorablePushNamed] with [DialogRoute].

For more information about state restoration, see [RestorationManager].

{@tool dartpad}
This sample demonstrates how to create a restorable Material dialog. This is accomplished by enabling state restoration by specifying [MaterialApp.restorationScopeId] and using [Navigator.restorablePush] to push [DialogRoute] when the button is tapped.

{@macro flutter.widgets.RestorationManager}

** See code in examples/api/lib/material/dialog/show_dialog.2.dart **
{@end-tool}

See also:

- [AlertDialog], for dialogs that have a row of buttons below a body.
- [SimpleDialog], which handles the scrolling of the contents and does not show buttons below its body.
- [Dialog], on which [SimpleDialog] and [AlertDialog] are based.
- [showCupertinoDialog], which displays an iOS-style dialog.
- [showGeneralDialog], which allows for customization of the dialog popup.
- [DisplayFeatureSubScreen], which documents the specifics of how [DisplayFeature]s can split the screen into sub-screens.
- <https://material.io/design/components/dialogs.html>
- <https://m3.material.io/components/dialogs>

