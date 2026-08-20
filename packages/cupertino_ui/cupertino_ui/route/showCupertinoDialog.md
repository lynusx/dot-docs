---
title: showCupertinoDialog
slug: showCupertinoDialog-function
---

```dart
Future<T?> showCupertinoDialog({
  required BuildContext context,
  required WidgetBuilder builder,
  String? barrierLabel,
  Color? barrierColor,
  bool useRootNavigator = true,
  bool barrierDismissible = false,
  RouteSettings? routeSettings,
  Offset? anchorPoint,
  bool? requestFocus,
})
```

Displays an iOS-style dialog above the current contents of the app, with iOS-style entrance and exit animations, modal barrier color, and modal barrier behavior (by default, the dialog is not dismissible with a tap on the barrier).

This function takes a `builder` which typically builds a [CupertinoAlertDialog] widget. Content below the dialog is dimmed with a [ModalBarrier]. The widget returned by the `builder` does not share a context with the location that [showCupertinoDialog] is originally called from. Use a [StatefulBuilder] or a custom [StatefulWidget] if the dialog needs to update dynamically.

The `context` argument is used to look up the [Navigator] for the dialog. It is only used when the method is called. Its corresponding widget can be safely removed from the tree before the dialog is closed.

The `useRootNavigator` argument is used to determine whether to push the dialog to the [Navigator] furthest from or nearest to the given `context`. By default, `useRootNavigator` is `true` and the dialog route created by this method is pushed to the root navigator.

{@template cupertino_ui.dialog.requestFocus}
The `requestFocus` argument is used to specify whether the dialog should request focus when shown.
{@endtemplate}
{@macro flutter.widgets.navigator.Route.requestFocus}

{@macro flutter.widgets.RawDialogRoute}

If the application has multiple [Navigator] objects, it may be necessary to call `Navigator.of(context, rootNavigator: true).pop(result)` to close the dialog rather than just `Navigator.pop(context, result)`.

Returns a [Future] that resolves to the value (if any) that was passed to [Navigator.pop] when the dialog was closed.

### State Restoration in Dialogs

Using this method will not enable state restoration for the dialog. In order to enable state restoration for a dialog, use [Navigator.restorablePush] or [Navigator.restorablePushNamed] with [CupertinoDialogRoute].

For more information about state restoration, see [RestorationManager].

<callout-box>

This sample demonstrates how to create a restorable Cupertino dialog. This is accomplished by enabling state restoration by specifying [CupertinoApp.restorationScopeId] and using [Navigator.restorablePush] to push [CupertinoDialogRoute] when the [CupertinoButton] is tapped.

{@macro flutter.widgets.RestorationManager}

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/route/show_cupertino_dialog.0.dart#body}

</callout-box>

See also:

- [CupertinoAlertDialog], an iOS-style alert dialog.
- [showDialog], which displays a Material-style dialog.
- [showGeneralDialog], which allows for customization of the dialog popup.
- [DisplayFeatureSubScreen], which documents the specifics of how [DisplayFeature]s can split the screen into sub-screens.
- <https://developer.apple.com/design/human-interface-guidelines/alerts/>
