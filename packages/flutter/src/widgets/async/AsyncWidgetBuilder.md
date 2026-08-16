---
title: AsyncWidgetBuilder
slug: AsyncWidgetBuilder-typedef
---

```dart
typedef AsyncWidgetBuilder<T> =
    Widget Function(BuildContext context, AsyncSnapshot<T> snapshot)
```

基于异步交互构建组件的策略签名。

另请参阅：

- [StreamBuilder]，它委托 [AsyncWidgetBuilder] 根据与 [Stream] 交互所得的快照来构建自身。
- [FutureBuilder]，它委托 [AsyncWidgetBuilder] 根据与 [Future] 交互所得的快照来构建自身。
