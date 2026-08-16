---
title: TreeSliverNodeBuilder
slug: TreeSliverNodeBuilder-typedef
---

```dart
typedef TreeSliverNodeBuilder =
    Widget Function(
      BuildContext context,
      TreeSliverNode<Object?> node,
      AnimationStyle animationStyle,
    )
```

用于创建 [Widget] 以在 [TreeSliver] 中表示给定 [TreeSliverNode] 的函数签名。

由 [TreeSliver.treeNodeBuilder] 使用，按需为树构建各行。
