---
title: AnimatedItemBuilder
slug: AnimatedItemBuilder-typedef
---

```dart
typedef AnimatedItemBuilder =
    Widget Function(
      BuildContext context,
      int index,
      Animation<double> animation,
    )
```

[AnimatedList]、[AnimatedList.separated] 与 [AnimatedGrid] 用于构建其带动画子组件的构建器回调签名。

[AnimatedList.separated] 也用这个签名构建其分隔符，并在对应条目被移除后为分隔符的退出过渡播放动画。

[context] 参数是构建组件所在的构建上下文，[index] 是待构建条目的索引，[animation] 是一个 [Animation]，应当用它为所构建组件的进入过渡播放动画。

对于 [AnimatedList.separated]，[index] 是被构建或移除的分隔符所对应条目的索引。对于 [AnimatedList.separated] 的 `removedSeparatorBuilder`，应使用 [animation] 为所构建组件的退出过渡播放动画。

另请参阅：

- [AnimatedRemovedItemBuilder]，一个用于以动画方式移除条目而非添加条目的构建器。
