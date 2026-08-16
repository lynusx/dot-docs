---
title: RestorationScope
slug: RestorationScope-class
---

为后代组件用于获取 [RestorationBucket] 的恢复 ID 创建一个新的作用域。

{@template flutter.widgets.RestorationScope}
恢复作用域会向组件树中插入一个 [RestorationBucket]，后代组件可以通过 [RestorationScope.of] 访问它。后代组件通常不会直接在该 bucket 中存储数据，而应当考虑使用 [RestorationBucket.claimChild] 从该作用域提供的 bucket 中获取一个子 bucket，并将自己的恢复数据存储在该子 bucket 中。
{@endtemplate}

该作用域插入组件树中的 bucket，是使用提供的 [restorationId] 从外层 [RestorationScope] 中获取的。如果该 [RestorationScope] 被移动到组件树中另一个 [RestorationScope] 之下的不同位置，那么该作用域所拥有的 bucket 及其所有子项和其中包含的数据也会一并移动到新的作用域。

如果 [restorationId] 为 null，或者不存在外层恢复作用域可供获取 bucket，那么本组件不会向后代提供 [RestorationBucket]。在这种情况下，后代组件调用 [RestorationScope.of] 时会得到 null 作为返回值，表示没有可用于存储恢复数据的 bucket，这会关闭该组件子树的状态恢复功能。

另请参阅：

- [RootRestorationScope]，将 [RestorationManager] 提供的根 bucket 插入组件树，并使其可通过 [RestorationScope.of] 供后代访问。
- [UnmanagedRestorationScope]，将一个给定的 [RestorationBucket] 插入组件树，并使其可通过 [RestorationScope.of] 供后代访问。
- [RestorationMixin]，可在 [State] 对象中使用它来管理 [StatefulWidget] 的恢复数据，而无需手动操作 [RestorationScope] 和 [RestorationBucket]。
- [RestorationManager]，介绍了 Flutter 中状态恢复的基本概念。

## 构造函数

### new

```dart
const RestorationScope({
  Key? key,
  required String? restorationId,
  required Widget child,
})
```

创建一个 [RestorationScope]。

将 [restorationId] 设为 null，会关闭 [child] 及其后代的状态恢复功能。

## 静态方法

### maybeOf

```dart
RestorationBucket? maybeOf(BuildContext context)
```

返回距 `context` 最近的祖先 [RestorationScope] 插入组件树中的 [RestorationBucket]。

{@template flutter.widgets.restoration.RestorationScope.bucket_warning}
为避免意外覆盖该 bucket 所有者已存储的数据，不应直接将数据存储在该方法返回的 bucket 中。应当考虑从返回的 bucket 中获取一个子 bucket（通过 [RestorationBucket.claimChild]），并将恢复数据存储在该子 bucket 中。
{@endtemplate}

如果该子树的状态恢复功能已关闭，此方法会返回 null。

调用此方法会在 [context] 中最近的 [RestorationScope]（如果存在的话）上创建一个依赖关系。

另请参阅：

- [RestorationScope.maybeOf]，与此方法类似，但如果找不到 [RestorationScope] 祖先则会触发断言。

### of

```dart
RestorationBucket of(BuildContext context)
```

返回距 `context` 最近的祖先 [RestorationScope] 插入组件树中的 [RestorationBucket]。

{@macro flutter.widgets.restoration.RestorationScope.bucket_warning}

如果该子树的状态恢复功能已关闭，此方法会在调试模式下触发断言，在发布模式下抛出异常。

调用此方法会在 [context] 中最近的 [RestorationScope] 上创建一个依赖关系。

另请参阅：

- [RestorationScope.maybeOf]，与此方法类似，但如果找不到 [RestorationScope] 祖先则返回 null。

## 实例属性

### child

组件树中位于本组件之下的组件。

{@macro flutter.widgets.ProxyWidget.child}

### restorationId

本组件用于从外层 [RestorationScope] 获取子 bucket 的恢复 ID。

从外层作用域获取到的子 bucket，会通过 [RestorationScope.of] 提供给后代组件使用。

如果该值为 null，后代调用 [RestorationScope.of] 会返回 null，这会实际关闭该子树的状态恢复功能。
