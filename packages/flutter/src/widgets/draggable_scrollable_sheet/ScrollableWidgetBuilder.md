---
title: ScrollableWidgetBuilder
slug: ScrollableWidgetBuilder-typedef
---

```dart
typedef ScrollableWidgetBuilder =
    Widget Function(BuildContext context, ScrollController scrollController)
```

一个方法的签名，提供 [BuildContext] 和 [ScrollController]，用于构建可能超出所在容器可拖动轴 [Axis] 的组件。

当某个组件预期拥有可滚动的子组件，并且同一垂直手势既要触发滚动、又要触发其他行为时，就会使用这个构建器。

例如，[DraggableScrollableSheet] 的使用者应把 [scrollController] 应用到某个 [ScrollView] 子类（如 [SingleChildScrollView]、[ListView] 或 [GridView]）上，以使整张表单都可以被拖动。
