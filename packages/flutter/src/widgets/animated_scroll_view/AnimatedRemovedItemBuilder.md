---
title: AnimatedRemovedItemBuilder
slug: AnimatedRemovedItemBuilder-typedef
---

```dart
typedef AnimatedRemovedItemBuilder =
    Widget Function(BuildContext context, Animation<double> animation)
```

[AnimatedListState.removeItem] 与 [AnimatedGridState.removeItem] 中使用的构建器回调签名，用于在子组件被移除后为其播放动画。

[context] 参数是构建组件所在的构建上下文，[animation] 是一个 [Animation]，应当用它为所构建组件的退出过渡播放动画。

另请参阅：

- [AnimatedItemBuilder]，一个用于以动画方式添加条目而非移除条目的构建器。
