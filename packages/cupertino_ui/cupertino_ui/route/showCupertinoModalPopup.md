---
title: showCupertinoModalPopup
slug: showCupertinoModalPopup-function
---

```dart
Future<T?> showCupertinoModalPopup({
  required BuildContext context,
  required WidgetBuilder builder,
  ImageFilter? filter,
  Color barrierColor = kCupertinoModalBarrierColor,
  bool barrierDismissible = true,
  bool useRootNavigator = true,
  bool semanticsDismissible = false,
  RouteSettings? routeSettings,
  Offset? anchorPoint,
  bool? requestFocus,
})
```

Shows a modal iOS-style popup that slides up from the bottom of the screen.

Such a popup is an alternative to a menu or a dialog and prevents the user from interacting with the rest of the app.

The `context` argument is used to look up the [Navigator] for the popup. It is only used when the method is called. Its corresponding widget can be safely removed from the tree before the popup is closed.

The `barrierColor` argument determines the [Color] of the barrier underneath the popup. When unspecified, the barrier color defaults to a light opacity black scrim based on iOS's dialog screens.

The `barrierDismissible` argument determines whether clicking outside the popup results in dismissal. It is `true` by default.

The `useRootNavigator` argument is used to determine whether to push the popup to the [Navigator] furthest from or nearest to the given `context`. It is `true` by default.

The `semanticsDismissible` argument is used to determine whether the semantics of the modal barrier are included in the semantics tree.

The `routeSettings` argument is used to provide [RouteSettings] to the created Route.

The `builder` argument typically builds a [CupertinoActionSheet] widget. Content below the widget is dimmed with a [ModalBarrier]. The widget built by the `builder` does not share a context with the location that [showCupertinoModalPopup] is originally called from. Use a [StatefulBuilder] or a custom [StatefulWidget] if the widget needs to update dynamically.

The [requestFocus] parameter is used to specify whether the popup should request focus when shown.
{@macro flutter.widgets.navigator.Route.requestFocus}

{@macro flutter.widgets.RawDialogRoute}

Returns a `Future` that resolves to the value that was passed to [Navigator.pop] when the popup was closed.

### State Restoration in Modals

Using this method will not enable state restoration for the modal. In order to enable state restoration for a modal, use [Navigator.restorablePush] or [Navigator.restorablePushNamed] with [CupertinoModalPopupRoute].

For more information about state restoration, see [RestorationManager].

<callout-box>

This sample demonstrates how to create a restorable Cupertino modal route. This is accomplished by enabling state restoration by specifying [CupertinoApp.restorationScopeId] and using [Navigator.restorablePush] to push [CupertinoModalPopupRoute] when the [CupertinoButton] is tapped.

{@macro flutter.widgets.RestorationManager}

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/route/show_cupertino_modal_popup.0.dart#body}

</callout-box>

See also:

- [DisplayFeatureSubScreen], which documents the specifics of how [DisplayFeature]s can split the screen into sub-screens.
- [CupertinoActionSheet], which is the widget usually returned by the `builder` argument to [showCupertinoModalPopup].
- <https://developer.apple.com/design/human-interface-guidelines/ios/views/action-sheets/>
