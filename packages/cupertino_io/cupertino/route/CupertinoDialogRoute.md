---
title: CupertinoDialogRoute
slug: CupertinoDialogRoute-class
---

A dialog route that shows an iOS-style dialog.

It is used internally by [showCupertinoDialog] or can be directly pushed onto the [Navigator] stack to enable state restoration. See [showCupertinoDialog] for a state restoration app example.

This function takes a `builder` which typically builds a [Dialog] widget. Content below the dialog is dimmed with a [ModalBarrier]. The widget returned by the `builder` does not share a context with the location that `showDialog` is originally called from. Use a [StatefulBuilder] or a custom [StatefulWidget] if the dialog needs to update dynamically.

The `context` argument is used to look up [CupertinoLocalizations.modalBarrierDismissLabel], which provides the modal with a localized accessibility label that will be used for the modal's barrier. However, a custom `barrierLabel` can be passed in as well.

The `barrierDismissible` argument is used to indicate whether tapping on the barrier will dismiss the dialog. It is `true` by default and cannot be `null`.

The `barrierColor` argument is used to specify the color of the modal barrier that darkens everything below the dialog. If `null`, then [CupertinoDynamicColor.resolve] is used to compute the modal color.

The `settings` argument define the settings for this route. See [RouteSettings] for details.

{@macro flutter.widgets.RawDialogRoute}

See also:

- [showCupertinoDialog], which is a way to display an iOS-style dialog.
- [showGeneralDialog], which allows for customization of the dialog popup.
- [showDialog], which displays a Material dialog.
- [DisplayFeatureSubScreen], which documents the specifics of how [DisplayFeature]s can split the screen into sub-screens.

## 构造函数

### new

```dart
CupertinoDialogRoute({
  required WidgetBuilder builder,
  required BuildContext context,
  bool barrierDismissible,
  Color? barrierColor,
  String? barrierLabel,
  Duration transitionDuration = const Duration(milliseconds: 250),
  RouteTransitionsBuilder? transitionBuilder,
  RouteSettings? settings,
  bool? requestFocus,
  Offset? anchorPoint,
})
```

A dialog route that shows an iOS-style dialog.

## 实例属性

### transitionBuilder

Custom transition builder
