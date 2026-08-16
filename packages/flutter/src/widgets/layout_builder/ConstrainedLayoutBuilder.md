---
title: ConstrainedLayoutBuilder
slug: ConstrainedLayoutBuilder-class
---

一个特化的 [AbstractLayoutBuilder]，其组件子树依赖于将施加给该组件的传入 [ConstraintType]。

{@template flutter.widgets.ConstrainedLayoutBuilder}
[builder] 函数会在以下情况下被调用：

- 该组件首次进行布局时。
- 父组件传入不同的布局约束时。
- 父组件更新该组件，且 [updateShouldRebuild] 返回 `true` 时。
- [builder] 函数所订阅的依赖项发生变化时。

如果父组件重复传入相同的约束，则在布局阶段**不会**调用 [builder] 函数。

如果某个祖先节点跳过了该子树的布局，导致约束过期，`builder` 会使用最后已知的约束进行重建。
{@endtemplate}

## 构造函数

### new

```dart
const ConstrainedLayoutBuilder({
  Key? key,
  required Widget Function(BuildContext context, ConstraintType constraints)
  builder,
})
```

创建一个将构建过程推迟到布局阶段的组件。
