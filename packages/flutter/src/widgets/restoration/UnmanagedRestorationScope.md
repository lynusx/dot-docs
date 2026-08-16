---
title: UnmanagedRestorationScope
slug: UnmanagedRestorationScope-class
---

将一个给定的 [RestorationBucket] 插入组件树，并使其可通过 [RestorationScope.of] 供后代访问。

{@macro flutter.widgets.RestorationScope}

如果 [bucket] 为 null，则不会向后代组件提供任何恢复 bucket（后代调用 [RestorationScope.of] 会返回 null）。由于没有可用于存储恢复数据的 bucket，这实际上会关闭该子树的状态恢复功能。

另请参阅：

- [RestorationScope]，将从外层恢复作用域获取的 bucket 插入组件树，并使其可通过 [RestorationScope.of] 供后代访问。
- [RootRestorationScope]，将 [RestorationManager] 提供的根 bucket 插入组件树，并使其可通过 [RestorationScope.of] 供后代访问。
- [RestorationMixin]，可在 [State] 对象中使用它来管理 [StatefulWidget] 的恢复数据，而无需手动操作 [RestorationScope] 和 [RestorationBucket]。
- [RestorationManager]，介绍了 Flutter 中状态恢复的基本概念。

## 构造函数

### new

```dart
const UnmanagedRestorationScope({
  Key? key,
  RestorationBucket? bucket,
  required Widget child,
})
```

创建一个 [UnmanagedRestorationScope]。

当 [bucket] 为 null 时，会关闭 [child] 及其后代的状态恢复功能。

## 实例属性

### bucket

本组件将要插入组件树中的 [RestorationBucket]。

后代组件可通过 [RestorationScope.of] 获取该 bucket。
