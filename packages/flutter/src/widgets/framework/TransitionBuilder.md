---
title: TransitionBuilder
slug: TransitionBuilder-typedef
---

```dart
typedef TransitionBuilder =
    Widget Function(BuildContext context, Widget? child)
```

给定一个 child 来构建组件的构建器。

这个 child 通常应该是所返回组件树的一部分。

被 [AnimatedBuilder.builder]、[ListenableBuilder.builder]、[WidgetsApp.builder] 和 [MaterialApp.builder] 使用。

另请参阅：

- [WidgetBuilder]：与之类似，但只接收一个 [BuildContext]。
- [IndexedWidgetBuilder]：与之类似，但还会接收一个索引。
- [ValueWidgetBuilder]：与之类似，但会接收一个值和一个 child。
