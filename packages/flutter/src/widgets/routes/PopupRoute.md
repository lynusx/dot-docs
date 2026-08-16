---
title: PopupRoute
slug: PopupRoute-class
---

一个将 widget 覆盖在当前路由之上的模态路由。

{@macro flutter.widgets.ModalRoute.barrierDismissible}

{@tool dartpad}
该示例展示了如何创建一个可关闭的对话框。

** See code in examples/api/lib/widgets/routes/popup_route.0.dart **
{@end-tool}

另请参阅：

- [ModalRoute],该类的基类。
- [Navigator.pop],用于关闭该路由。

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

初始化该 [PopupRoute]。
