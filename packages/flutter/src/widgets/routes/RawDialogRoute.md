---
title: RawDialogRoute
slug: RawDialogRoute-class
---

A general dialog route which allows for customization of the dialog popup.

It is used internally by [showGeneralDialog] or can be directly pushed onto the [Navigator] stack to enable state restoration. See [showGeneralDialog] for a state restoration app example.

This function takes a `pageBuilder`, which typically builds a dialog. Content below the dialog is dimmed with a [ModalBarrier]. The widget returned by the `builder` does not share a context with the location that `showDialog` is originally called from. Use a [StatefulBuilder] or a custom [StatefulWidget] if the dialog needs to update dynamically.

The `barrierDismissible` argument is used to indicate whether tapping on the barrier will dismiss the dialog. It is `true` by default and cannot be `null`.

The `barrierColor` argument is used to specify the color of the modal barrier that darkens everything below the dialog. If `null`, the default color `Colors.black54` is used.

The `settings` argument define the settings for this route. See [RouteSettings] for details.

{@template flutter.widgets.RawDialogRoute}
A [DisplayFeature] can split the screen into sub-screens. The closest one to [anchorPoint] is used to render the content.

If no [anchorPoint] is provided, then [Directionality] is used:

- for [TextDirection.ltr], [anchorPoint] is `Offset.zero`, which will cause the content to appear in the top-left sub-screen.
- for [TextDirection.rtl], [anchorPoint] is `Offset(double.maxFinite, 0)`, which will cause the content to appear in the top-right sub-screen.

If no [anchorPoint] is provided, and there is no [Directionality] ancestor widget in the tree, then the widget asserts during build in debug mode.
{@endtemplate}

See also:

- [DisplayFeatureSubScreen], which documents the specifics of how [DisplayFeature]s can split the screen into sub-screens.
- [showGeneralDialog], which is a way to display a RawDialogRoute.
- [showDialog], which is a way to display a DialogRoute.
- [showCupertinoDialog], which displays an iOS-style dialog.

## 构造函数

### new

```dart
RawDialogRoute({
  required RoutePageBuilder pageBuilder,
  bool barrierDismissible = true,
  Color? barrierColor = const Color(0x80000000),
  String? barrierLabel,
  Duration transitionDuration = const Duration(milliseconds: 200),
  RouteTransitionsBuilder? transitionBuilder,
  RouteSettings? settings,
  bool? requestFocus,
  Offset? anchorPoint,
  TraversalEdgeBehavior? traversalEdgeBehavior,
  TraversalEdgeBehavior? directionalTraversalEdgeBehavior,
  bool fullscreenDialog = false,
})
```

A general dialog route which allows for customization of the dialog popup.

## 实例属性

### anchorPoint
{@macro flutter.widgets.DisplayFeatureSubScreen.anchorPoint}

### fullscreenDialog
override
{@template flutter.widgets.RawDialogRoute.fullscreenDialog}
Whether this route is a full-screen dialog.

In Material and Cupertino, being fullscreen has the effects of making the app bars have a close button instead of a back button. On iOS, dialogs transitions animate differently and are also not closeable with the back swipe gesture.
{@endtemplate}

