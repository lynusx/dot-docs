---
title: RootRestorationScope
slug: RootRestorationScope-class
---

将 [RestorationManager.rootBucket] 的一个子 bucket 插入组件树，并使其可通过 [RestorationScope.of] 供后代访问。

本组件通常用在组件树的根附近，用于为整个应用启用状态恢复功能。对于其他所有使用场景，应当考虑改用普通的 [RestorationScope]。

根恢复 bucket 只能从 [RestorationManager] 异步获取。为确保所提供的 [child] 在首次构建时就有恢复数据可用，[RootRestorationScope] 会先构建一个空的 [Container] 而非实际的 [child]，直到根 bucket 可用为止。为了不让用户看到这个空容器，[RootRestorationScope] 还会在显示该容器期间延迟渲染第一帧。在应用启动时显示启动画面的平台上，启动画面会一直保持显示（从而遮住空容器），直到该 bucket 可用且 [child] 已准备好构建为止。

本组件的具体行为取决于其祖先节点：如果 [RootRestorationScope] 通过 [RestorationScope.of] 找不到祖先恢复 bucket，它会使用提供的 [restorationId] 从根恢复 bucket（[RestorationManager.rootBucket]）中获取一个子 bucket，并将该 bucket 插入组件树中，供后代通过 [RestorationScope.of] 访问。如果 [RootRestorationScope] 通过 [RestorationScope.of] 找到了非 null 的祖先恢复 bucket，它则会表现得像一个普通的 [RestorationScope]：从该祖先获取一个子 bucket，并将其插入组件树。

与 [RestorationScope] 组件不同的是，只要 [restorationId] 不为 null 且 [RestorationManager] 能够提供根 bucket，[RootRestorationScope] 就能保证后代拥有可用于存储恢复数据的 bucket。换句话说，如果 [restorationId] 不为 null，它会强制为该子树启用状态恢复功能。

如果 [restorationId] 为 null，则不会向后代提供任何 bucket，这实际上会关闭该子树的状态恢复功能。

另请参阅：

- [RestorationScope]，将从外层恢复作用域获取的 bucket 插入组件树，并使其可通过 [RestorationScope.of] 供后代访问。
- [UnmanagedRestorationScope]，将一个给定的 [RestorationBucket] 插入组件树，并使其可通过 [RestorationScope.of] 供后代访问。
- [RestorationMixin]，可在 [State] 对象中使用它来管理 [StatefulWidget] 的恢复数据，而无需手动操作 [RestorationScope] 和 [RestorationBucket]。
- [RestorationManager]，介绍了 Flutter 中状态恢复的基本概念。

## 构造函数

### new

```dart
const RootRestorationScope({
  Key? key,
  required String? restorationId,
  required Widget child,
})
```

创建一个 [RootRestorationScope]。

将 [restorationId] 设为 null，会关闭 [child] 及其后代的状态恢复功能。

## 实例属性

### child

组件树中位于本组件之下的组件。

{@macro flutter.widgets.ProxyWidget.child}

### restorationId

用于标识本组件将插入组件树中的子 bucket 的恢复 ID。

如果该值为 null，则不会向后代提供任何 bucket，该子树的状态恢复功能实际上会被关闭。
