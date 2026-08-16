---
title: HeroPlaceholderBuilder
slug: HeroPlaceholderBuilder-typedef
---

```dart
typedef HeroPlaceholderBuilder =
    Widget Function(BuildContext context, Size heroSize, Widget child)
```

根据给定的子组件和 [Size] 构建 [Hero] 占位组件的函数签名。

该子组件可以选择性地成为返回组件树的一部分。返回的组件通常应被约束为 [heroSize]，如果它不会隐式地满足这一约束的话。

另请参阅：

- [TransitionBuilder]，与此类似，但只接受一个 [BuildContext] 和一个子组件。
