---
title: WidgetBuilder
slug: WidgetBuilder-typedef
---

```dart
typedef WidgetBuilder = Widget Function(BuildContext context)
```

创建组件的函数的函数签名，例如 [StatelessWidget.build] 或 [State.build]。

被 [Builder.builder]、[OverlayEntry.builder] 等使用。

另请参阅：

- [IndexedWidgetBuilder]：与之类似，但还会接收一个索引。
- [TransitionBuilder]：与之类似，但还会接收一个 child。
- [ValueWidgetBuilder]：与之类似，但会接收一个值和一个 child。
