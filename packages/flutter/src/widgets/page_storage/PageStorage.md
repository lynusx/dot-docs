---
title: PageStorage
slug: PageStorage-class
---

建立一个子树，使其中的组件可以选择在被销毁后持久化保存其状态。

[PageStorage] 用于保存和恢复那些生命周期可以超出组件本身的值。例如，当多个页面被组织在标签页（tab）中时，某个页面被切换出去后，其组件会被销毁，状态也随之丢失。通过在根部添加一个 [PageStorage]，并为每个页面添加一个 [PageStorageKey]，该页面的部分状态（例如 [Scrollable] 组件的滚动位置）就会自动保存到离它最近的祖先 [PageStorage] 中，并在切换回来时恢复。

通常你不需要显式使用 [PageStorage]，因为路由（route）中已经包含了它。

如果启用了 [ScrollController.keepScrollOffset]，[Scrollable] 会使用 [PageStorageKey] 来保存其 [ScrollPosition]。当在该组件最近的祖先 [PageStorage] 范围内（例如在同一个路由内）出现多个可滚动组件（[ListView]、[SingleChildScrollView]、[TextField] 等）时，若要独立保存它们各自的位置，必须为每一个组件指定唯一的 [PageStorageKey]，或者将其中某些组件的 `keepScrollOffset` 属性设为 false 以阻止其保存位置。

{@tool dartpad}
本示例演示了如何显式使用 [PageStorage] 来存储其子页面的状态。每个页面都包含一个可滚动列表，借助 [PageStorageKey] 的帮助，在标签页之间切换时其位置会被保留。

** See code in examples/api/lib/widgets/page_storage/page_storage.0.dart **
{@end-tool}

另请参阅：

- [ModalRoute]，其中已经包含了此类。

## 构造函数

### new

```dart
const PageStorage({
  Key? key,
  required PageStorageBucket bucket,
  required Widget child,
})
```

创建一个为其后代组件提供存储桶（storage bucket）的组件。

## 静态方法

### maybeOf

```dart
PageStorageBucket? maybeOf(BuildContext context)
```

从包含给定 context 的最近 [PageStorage] 组件实例中获取其 [PageStorageBucket]。

如果不存在，则返回 null。

典型用法如下：

```dart
PageStorageBucket? bucket = PageStorage.of(context);
```

此方法可能开销较大（它会遍历 element 树）。

另请参阅：

- [PageStorage.of]，与此方法类似，但如果找不到 [PageStorage] 祖先，会触发断言。

### of

```dart
PageStorageBucket of(BuildContext context)
```

从包含给定 context 的最近 [PageStorage] 组件实例中获取其 [PageStorageBucket]。

如果找不到祖先，此方法会在调试模式下触发断言，并在发布模式下抛出异常。

典型用法如下：

```dart
PageStorageBucket bucket = PageStorage.of(context);
```

此方法可能开销较大（它会遍历 element 树）。

另请参阅：

- [PageStorage.maybeOf]，与此方法类似，但如果找不到 [PageStorage] 祖先，会返回 null。

## 实例属性

### bucket

该子树所使用的页面存储桶。

### child

组件树中位于该组件之下的组件。

{@macro flutter.widgets.ProxyWidget.child}
