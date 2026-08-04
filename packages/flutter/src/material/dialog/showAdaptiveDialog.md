---
title: showAdaptiveDialog
slug: showAdaptiveDialog-function
---

```dart
Future<T?> showAdaptiveDialog({
  required BuildContext context,
  required WidgetBuilder builder,
  bool? barrierDismissible,
  Color? barrierColor,
  String? barrierLabel,
  bool useSafeArea = true,
  bool useRootNavigator = true,
  RouteSettings? routeSettings,
  Offset? anchorPoint,
  TraversalEdgeBehavior? traversalEdgeBehavior,
  bool? requestFocus,
  AnimationStyle? animationStyle,
})
```

Displays either a Material or Cupertino dialog depending on platform.

On most platforms this function will act the same as [showDialog], except for iOS and macOS, in which case it will act the same as [showCupertinoDialog].

On Cupertino platforms, [barrierColor], [useSafeArea], and [traversalEdgeBehavior] are ignored.

