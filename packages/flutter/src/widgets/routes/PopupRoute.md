---
title: PopupRoute
slug: PopupRoute-class
---

A modal route that overlays a widget over the current route.

{@macro flutter.widgets.ModalRoute.barrierDismissible}

{@tool dartpad}
This example shows how to create a dialog box that is dismissible.

** See code in examples/api/lib/widgets/routes/popup_route.0.dart **
{@end-tool}

See also:

- [ModalRoute], which is the base class for this class.
- [Navigator.pop], which is used to dismiss the route.

## 构造函数

### new

```dart
PopupRoute({
  RouteSettings? settings,
  bool? requestFocus,
  ui.ImageFilter? filter,
  TraversalEdgeBehavior? traversalEdgeBehavior,
  TraversalEdgeBehavior? directionalTraversalEdgeBehavior,
})
```

Initializes the [PopupRoute].

