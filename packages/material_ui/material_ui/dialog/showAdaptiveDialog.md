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

根据平台显示 Material 或 Cupertino 对话框。

在大多数平台上，此函数的行为与 [showDialog] 相同，但在 iOS 和 macOS 上例外，此时其行为与 [showCupertinoDialog] 相同。

在 Cupertino 平台上，[barrierColor]、[useSafeArea] 和 [traversalEdgeBehavior] 会被忽略。
