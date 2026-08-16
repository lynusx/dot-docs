---
title: ListView
slug: ListView-class
---

线性排列的可滚动组件列表。

{@youtube 560 315 https://www.youtube.com/watch?v=KJpkjHGiI5A}

[ListView] 是最常用的滚动组件。它沿滚动方向依次显示各个子组件。在交叉轴方向上，子组件需要填满 [ListView]。

如果非空，[itemExtent] 会强制子组件在滚动方向上具有指定的尺寸。

如果非空，[prototypeItem] 会强制子组件在滚动方向上具有与给定组件相同的尺寸。

指定 [itemExtent] 或 [prototypeItem] 比让子组件自行确定尺寸更高效，因为滚动机制可以借助预先获知的子组件尺寸来节省开销，例如在滚动位置发生剧烈变化时。

不能同时指定 [itemExtent] 和 [prototypeItem]，只能指定其中一个或都不指定。

构造 [ListView] 有四种方式：

1. 默认构造函数接受一个显式的子组件 [List<Widget>]。此构造函数适用于子组件数量较少的列表视图，因为构造该 [List] 需要为列表视图中可能显示的每个子组件都做处理，而不仅仅是实际可见的那些子组件。

2. [ListView.builder] 构造函数接受一个 [IndexedWidgetBuilder]，按需构建子组件。此构造函数适用于包含大量（或无限数量）子组件的列表视图，因为构建器只会针对实际可见的子组件调用。

3. [ListView.separated] 构造函数接受两个 [IndexedWidgetBuilder]：`itemBuilder` 按需构建子项，`separatorBuilder` 同样按需构建出现在子项之间的分隔符子组件。此构造函数适用于子组件数量固定的列表视图。

4. [ListView.custom] 构造函数接受一个 [SliverChildDelegate]，可用于自定义子组件模型的其他方面。例如，[SliverChildDelegate] 可以控制用于估算不可见子组件尺寸的算法。

要控制滚动视图的初始滚动偏移量，可提供一个设置了 [ScrollController.initialScrollOffset] 属性的 [controller]。

默认情况下，[ListView] 会自动为列表可滚动区域的边界添加内边距，以避免 [MediaQuery] 所指示的部分遮挡。要避免这种行为，可将 [padding] 属性覆盖为零。

{@tool snippet}
此示例使用 [ListView] 的默认构造函数，接受一个显式的子组件 [List<Widget>]。该 [ListView] 的子组件由带有 [Text] 的 [Container] 组成。

![A ListView of 3 amber colored containers with sample text.](https://flutter.github.io/assets-for-api-docs/assets/widgets/list_view.png)

```dart
ListView(
  padding: const EdgeInsets.all(8),
  children: <Widget>[
    Container(
      height: 50,
      color: Colors.amber[600],
      child: const Center(child: Text('Entry A')),
    ),
    Container(
      height: 50,
      color: Colors.amber[500],
      child: const Center(child: Text('Entry B')),
    ),
    Container(
      height: 50,
      color: Colors.amber[100],
      child: const Center(child: Text('Entry C')),
    ),
  ],
)
```

{@end-tool}

{@tool snippet}
此示例与上一个示例类似，使用 [ListView.builder] 构造函数创建了相同的列表。借助 [IndexedWidgetBuilder]，子组件会被延迟构建，且数量可以是无限的。

![A ListView of 3 amber colored containers with sample text.](https://flutter.github.io/assets-for-api-docs/assets/widgets/list_view_builder.png)

```dart
final List<String> entries = <String>['A', 'B', 'C'];
final List<int> colorCodes = <int>[600, 500, 100];

Widget build(BuildContext context) {
  return ListView.builder(
    padding: const EdgeInsets.all(8),
    itemCount: entries.length,
    itemBuilder: (BuildContext context, int index) {
      return Container(
        height: 50,
        color: Colors.amber[colorCodes[index]],
        child: Center(child: Text('Entry ${entries[index]}')),
      );
    }
  );
}
```

{@end-tool}

{@tool snippet}
此示例延续前面几个示例，使用 [ListView.separated] 创建了一个类似的列表。这里使用 [Divider] 作为分隔符。

![A ListView of 3 amber colored containers with sample text and a Divider between each of them.](https://flutter.github.io/assets-for-api-docs/assets/widgets/list_view_separated.png)

```dart
final List<String> entries = <String>['A', 'B', 'C'];
final List<int> colorCodes = <int>[600, 500, 100];

Widget build(BuildContext context) {
  return ListView.separated(
    padding: const EdgeInsets.all(8),
    itemCount: entries.length,
    itemBuilder: (BuildContext context, int index) {
      return Container(
        height: 50,
        color: Colors.amber[colorCodes[index]],
        child: Center(child: Text('Entry ${entries[index]}')),
      );
    },
    separatorBuilder: (BuildContext context, int index) {
      return const SizedBox(
        height: 1.0,
        width: double.infinity,
        child: ColoredBox(color: Color(0xFF000000)),
      );
    },
  );
}
```

{@end-tool}

## 子组件元素的生命周期

### 创建

在列表布局过程中，可见子组件的元素、状态和渲染对象会基于既有组件（例如使用默认构造函数时）或延迟提供的组件（例如使用 [ListView.builder] 构造函数时）延迟创建。

### 销毁

当子组件滚出可见区域时，与之关联的元素子树、状态和渲染对象会被销毁。当滚动回来时，列表中相同位置的新子组件会连同新的元素、状态和渲染对象一起被延迟重新创建。

### 减少销毁的影响

为了在子组件元素滚入和滚出可见区域时保留状态，可以采取以下方案：

- 将非平凡的 UI 状态驱动业务逻辑的所有权移出列表子组件子树。例如，如果列表包含来自缓存网络响应的帖子及其点赞数，应将帖子列表和点赞数存储在列表外部的数据模型中。让列表子组件的 UI 子树能够方便地从这个可信数据源模型对象重新创建。子组件子树中只使用 [StatefulWidget] 来存储瞬时的 UI 状态。

- 让 [KeepAlive] 成为需要被保留的列表子组件子树的根组件。[KeepAlive] 组件会将该子树顶层渲染对象子组件标记为需要保活。当关联的顶层渲染对象滚出可见区域时，列表会将该子组件的渲染对象（及其相关联的元素和状态）保留在缓存列表中，而不是销毁它们。当重新滚入可见区域时，该渲染对象会按原样重新绘制（前提是其间未被标记为脏）。

这种方式只有在 `addAutomaticKeepAlives` 和 `addRepaintBoundaries` 均为 false 时才有效，因为这两个参数会导致 [ListView] 用其他组件包裹每个子组件子树。

- 使用 [AutomaticKeepAlive] 组件（当 `addAutomaticKeepAlives` 为 true 时会默认插入）。[AutomaticKeepAlive] 允许后代组件自行控制该子树是否真正被保活。这一行为与 [KeepAlive] 形成对比，后者会无条件地保活子树。

举例来说，[EditableText] 组件会在其文本输入框获得输入焦点时，向其所在的列表子组件元素子树发出保活信号。如果它没有焦点，且没有其他后代通过 [KeepAliveNotification] 发出保活信号，那么该列表子组件元素子树在滚出可见区域时就会被销毁。

[AutomaticKeepAlive] 的后代组件通常通过使用 [AutomaticKeepAliveClientMixin]，实现 [AutomaticKeepAliveClientMixin.wantKeepAlive] getter 并调用 [AutomaticKeepAliveClientMixin.updateKeepAlive] 来发出保活信号。

## 迁移到 [CustomScrollView]

[ListView] 本质上是一个 [CustomScrollView]，其 [CustomScrollView.slivers] 属性中只包含单个 [SliverList]。

如果 [ListView] 已无法满足需求，例如滚动视图需要同时包含列表和网格，或者列表需要与 [SliverAppBar] 组合使用等，可以直接将代码从使用 [ListView] 移植为直接使用 [CustomScrollView]。

[ListView] 上的 [key]、[scrollDirection]、[reverse]、[controller]、[primary]、[physics] 和 [shrinkWrap] 属性可直接对应到 [CustomScrollView] 上同名的属性。

[CustomScrollView.slivers] 属性应是一个包含以下内容之一的列表：

- 若 [itemExtent] 和 [prototypeItem] 均为 null，则为 [SliverList]；
- 若 [itemExtent] 不为 null，则为 [SliverFixedExtentList]；或
- 若 [prototypeItem] 不为 null，则为 [SliverPrototypeExtentList]。

[ListView] 上的 [childrenDelegate] 属性对应 [SliverList.delegate]（或 [SliverFixedExtentList.delegate]）属性。[ListView] 构造函数的 `children` 参数对应于将 [childrenDelegate] 设为使用同一参数的 [SliverChildListDelegate]。[ListView.builder] 构造函数的 `itemBuilder` 和 `itemCount` 参数对应于将 [childrenDelegate] 设为使用等效参数的 [SliverChildBuilderDelegate]。

[padding] 属性对应于在 [CustomScrollView.slivers] 属性中放置一个 [SliverPadding]（而不是直接放列表本身），并让 [SliverList] 作为该 [SliverPadding] 的子组件。

[CustomScrollView] 不会像 [ListView] 那样自动避开 [MediaQuery] 造成的遮挡。要重现这一行为，需将 sliver 包裹在 [SliverSafeArea] 中。

一旦代码迁移到使用 [CustomScrollView]，就可以在 [CustomScrollView.slivers] 列表中添加其他 sliver，例如 [SliverGrid] 或 [SliverAppBar]。

{@tool snippet}

下面是两个简短的代码片段，展示了一个 [ListView] 及其使用 [CustomScrollView] 的等效实现：

```dart
ListView(
  padding: const EdgeInsets.all(20.0),
  children: const <Widget>[
    Text("I'm dedicating every day to you"),
    Text('Domestic life was never quite my style'),
    Text('When you smile, you knock me out, I fall apart'),
    Text('And I thought I was so smart'),
  ],
)
```

{@end-tool}
{@tool snippet}

```dart
CustomScrollView(
  slivers: <Widget>[
    SliverPadding(
      padding: const EdgeInsets.all(20.0),
      sliver: SliverList(
        delegate: SliverChildListDelegate(
          <Widget>[
            const Text("I'm dedicating every day to you"),
            const Text('Domestic life was never quite my style'),
            const Text('When you smile, you knock me out, I fall apart'),
            const Text('And I thought I was so smart'),
          ],
        ),
      ),
    ),
  ],
)
```

{@end-tool}

## 空列表的特殊处理

一种常见的设计模式是为空列表提供自定义界面。在 Flutter 中实现这一点的最佳方式，就是在构建时根据条件用你想要为空列表状态展示的组件替换 [ListView]：

{@tool snippet}

简单的空列表界面示例：

```dart
Widget build(BuildContext context) {
  return Scaffold(
    appBar: AppBar(title: const Text('Empty List Test')),
    body: itemCount > 0
      ? ListView.builder(
          itemCount: itemCount,
          itemBuilder: (BuildContext context, int index) {
            return ListTile(
              title: Text('Item ${index + 1}'),
            );
          },
        )
      : const Center(child: Text('No items')),
  );
}
```

{@end-tool}

## 列表项的选择

[ListView] 没有内置的选中项概念。有关调用方如何实现基本的项目选择功能的简单示例，请参阅 [ListTile.selected]。

{@tool dartpad}
此示例展示了在 [ListView] 或 [GridView] 中自定义实现 [ListTile] 选择功能的方式。长按任意 [ListTile] 即可启用选择模式。

** See code in examples/api/lib/widgets/scroll_view/list_view.0.dart **
{@end-tool}

{@macro flutter.widgets.BoxScroll.scrollBehaviour}

{@macro flutter.widgets.ScrollView.PageStorage}

另请参阅：

- [SingleChildScrollView]，具有单个子组件的可滚动组件。
- [PageView]，一个滚动列表，其中每个子组件的尺寸都与视口相同。
- [GridView]，可滚动的二维组件数组。
- [CustomScrollView]，使用 sliver 创建自定义滚动效果的可滚动组件。
- [ListBody]，以类似方式排列子组件，但不具备滚动能力。
- [ScrollNotification] 与 [NotificationListener]，可用于在不使用 [ScrollController] 的情况下监视滚动位置。
- [布局组件目录](https://docs.flutter.dev/ui/widgets/layout)。
- Cookbook：[使用列表](https://docs.flutter.dev/cookbook/lists/basic-list)
- Cookbook：[处理长列表](https://docs.flutter.dev/cookbook/lists/long-lists)
- Cookbook：[创建水平列表](https://docs.flutter.dev/cookbook/lists/horizontal-list)
- Cookbook：[创建含不同类型项的列表](https://docs.flutter.dev/cookbook/lists/mixed-list)
- Cookbook：[实现滑动删除](https://docs.flutter.dev/cookbook/gestures/dismissible)

## 构造函数

### new

```dart
ListView({
  Key? key,
  Axis scrollDirection,
  bool reverse,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  bool shrinkWrap,
  EdgeInsetsGeometry? padding,
  double? itemExtent,
  ItemExtentBuilder? itemExtentBuilder,
  Widget? prototypeItem,
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  bool addSemanticIndexes = true,
  double? cacheExtent,
  ScrollCacheExtent? scrollCacheExtent,
  List<Widget> children = const <Widget>[],
  int? semanticChildCount,
  DragStartBehavior dragStartBehavior,
  ScrollViewKeyboardDismissBehavior? keyboardDismissBehavior,
  String? restorationId,
  Clip clipBehavior,
  HitTestBehavior hitTestBehavior,
})
```

根据显式的 [List] 创建可滚动的线性组件数组。

此构造函数适用于子组件数量较少的列表视图，因为构造该 [List] 需要为列表视图中可能显示的每个子组件都做处理，而不仅仅是实际可见的那些子组件。

与框架中的其他组件一样，此组件期望传入的 [children] 列表在传入后不会被修改。更多细节请参阅 [SliverChildListDelegate.children] 处的文档。

通常使用 [ListView.builder] 按需创建子组件效率更高，因为它会按需延迟创建子组件。

`addAutomaticKeepAlives` 参数对应 [SliverChildListDelegate.addAutomaticKeepAlives] 属性。`addRepaintBoundaries` 参数对应 [SliverChildListDelegate.addRepaintBoundaries] 属性。`addSemanticIndexes` 参数对应 [SliverChildListDelegate.addSemanticIndexes] 属性。这些参数均不能为 null。

### builder

```dart
ListView.builder({
  Key? key,
  Axis scrollDirection,
  bool reverse,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  bool shrinkWrap,
  EdgeInsetsGeometry? padding,
  double? itemExtent,
  ItemExtentBuilder? itemExtentBuilder,
  Widget? prototypeItem,
  required NullableIndexedWidgetBuilder itemBuilder,
  ChildIndexGetter? findChildIndexCallback,
  int? itemCount,
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  bool addSemanticIndexes = true,
  double? cacheExtent,
  ScrollCacheExtent? scrollCacheExtent,
  int? semanticChildCount,
  DragStartBehavior dragStartBehavior,
  ScrollViewKeyboardDismissBehavior? keyboardDismissBehavior,
  String? restorationId,
  Clip clipBehavior,
  HitTestBehavior hitTestBehavior,
})
```

创建按需生成的可滚动线性组件数组。

此构造函数适用于包含大量（或无限数量）子组件的列表视图，因为构建器只会针对实际可见的子组件调用。

提供非空的 `itemCount` 能提升 [ListView] 估算最大滚动范围的能力。

`itemBuilder` 回调只会以大于或等于零且小于 `itemCount` 的索引调用。

{@template flutter.widgets.ListView.builder.itemBuilder}
`itemBuilder` 允许返回 `null`。如果返回 `null`，滚动视图会停止调用 `itemBuilder`，即便尚未达到 `itemCount`。由于返回了 `null`，除非用户已到达 [ScrollView] 的末尾，否则 [ScrollPosition.maxScrollExtent] 将不准确。这也可能导致 [Scrollbar] 随用户滚动而不断变长。

若需要更精确的 [ScrollMetrics]，请考虑指定 `itemCount`。
{@endtemplate}

`itemBuilder` 每次被调用时都应始终创建新的组件实例。应避免使用返回先前已构造组件的构建器；如果列表视图的子组件是提前创建的，或者是在 [ListView] 本身创建时一次性全部创建的，使用 [ListView] 构造函数会更高效。而效率更高的做法，是使用此构造函数的 `itemBuilder` 回调按需创建实例。

{@macro flutter.widgets.PageView.findChildIndexCallback}

`addAutomaticKeepAlives` 参数对应 [SliverChildBuilderDelegate.addAutomaticKeepAlives] 属性。`addRepaintBoundaries` 参数对应 [SliverChildBuilderDelegate.addRepaintBoundaries] 属性。`addSemanticIndexes` 参数对应 [SliverChildBuilderDelegate.addSemanticIndexes] 属性。这些参数均不能为 null。

### custom

```dart
const ListView.custom({
  Key? key,
  Axis scrollDirection,
  bool reverse,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  bool shrinkWrap,
  EdgeInsetsGeometry? padding,
  double? itemExtent,
  Widget? prototypeItem,
  ItemExtentBuilder? itemExtentBuilder,
  required SliverChildDelegate childrenDelegate,
  double? cacheExtent,
  ScrollCacheExtent? scrollCacheExtent,
  int? semanticChildCount,
  DragStartBehavior dragStartBehavior,
  ScrollViewKeyboardDismissBehavior? keyboardDismissBehavior,
  String? restorationId,
  Clip clipBehavior,
  HitTestBehavior hitTestBehavior,
})
```

创建具有自定义子组件模型的可滚动线性组件数组。

例如，自定义子组件模型可以控制用于估算不可见子组件尺寸的算法。

{@tool dartpad}
此示例展示了一个使用自定义 [SliverChildBuilderDelegate] 来支持子组件重新排序的 [ListView]。

** See code in examples/api/lib/widgets/scroll_view/list_view.1.dart **
{@end-tool}

### separated

```dart
ListView.separated({
  Key? key,
  Axis scrollDirection,
  bool reverse,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  bool shrinkWrap,
  EdgeInsetsGeometry? padding,
  required NullableIndexedWidgetBuilder itemBuilder,
  @Deprecated(
    'Use findItemIndexCallback instead. '
    'findChildIndexCallback returns child indices (which include separators), '
    'while findItemIndexCallback returns item indices (which do not). '
    'If you were multiplying results by 2 to account for separators, '
    'you can remove that workaround when migrating to findItemIndexCallback. '
    'This feature was deprecated after v3.37.0-1.0.pre.',
  )
  ChildIndexGetter? findChildIndexCallback,
  ChildIndexGetter? findItemIndexCallback,
  required IndexedWidgetBuilder separatorBuilder,
  required int itemCount,
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  bool addSemanticIndexes = true,
  double? cacheExtent,
  ScrollCacheExtent? scrollCacheExtent,
  DragStartBehavior dragStartBehavior,
  ScrollViewKeyboardDismissBehavior? keyboardDismissBehavior,
  String? restorationId,
  Clip clipBehavior,
  HitTestBehavior hitTestBehavior,
})
```

创建一个固定长度、可滚动的线性数组，其中的列表"项"由列表"分隔符"隔开。

此构造函数适用于包含大量项和分隔符子组件的列表视图，因为构建器只会针对实际可见的子组件调用。

`itemBuilder` 回调将以大于或等于零且小于 `itemCount` 的索引调用。

分隔符只出现在列表项之间：分隔符 0 出现在项 0 之后，最后一个分隔符出现在最后一项之前。

`separatorBuilder` 回调将以大于或等于零且小于 `itemCount - 1` 的索引调用。

`itemBuilder` 和 `separatorBuilder` 回调每次被调用时都应始终创建新的组件实例。应避免使用返回先前已构造组件的构建器；如果列表视图的子组件是提前创建的，或者是在 [ListView] 本身创建时一次性全部创建的，使用 [ListView] 构造函数会更高效。

{@macro flutter.widgets.ListView.builder.itemBuilder}

{@macro flutter.widgets.PageView.findChildIndexCallback}

{@template flutter.widgets.ListView.separated.findItemIndexCallback}
[findItemIndexCallback] 返回的是项索引（不含分隔符），这与已废弃的 [findChildIndexCallback] 不同，后者返回的是子组件索引（包含项和分隔符）。

例如，在一个有 3 项和 2 个分隔符的列表中：

- 项索引：0、1、2
- 子组件索引：0（项）、1（分隔符）、2（项）、3（分隔符）、4（项）

如果列表项的顺序日后可能发生变化，应实现此回调。如果为 null，重新排序项目可能导致状态丢失，因为组件可能无法映射到其原有的 [RenderObject]。
{@endtemplate}

{@tool snippet}

此示例展示了如何创建 [ListTile] 列表项由 [Divider] 分隔的 [ListView]。

```dart
ListView.separated(
  itemCount: 25,
  separatorBuilder: (BuildContext context, int index) {
    return const SizedBox(
      height: 1.0,
      width: double.infinity,
      child: ColoredBox(color: Color(0xFF000000)),
    );
  },
  itemBuilder: (BuildContext context, int index) {
    return ListTile(
      title: Text('item $index'),
    );
  },
)
```

{@end-tool}

`addAutomaticKeepAlives` 参数对应 [SliverChildBuilderDelegate.addAutomaticKeepAlives] 属性。`addRepaintBoundaries` 参数对应 [SliverChildBuilderDelegate.addRepaintBoundaries] 属性。`addSemanticIndexes` 参数对应 [SliverChildBuilderDelegate.addSemanticIndexes] 属性。这些参数均不能为 null。

## 实例属性

### childrenDelegate

为 [ListView] 提供子组件的代理。

[ListView.custom] 构造函数允许你显式指定该代理。[ListView] 和 [ListView.builder] 构造函数分别会创建包装给定 [List] 和 [IndexedWidgetBuilder] 的 [childrenDelegate]。

### itemExtent

{@template flutter.widgets.list_view.itemExtent}
如果非空，会强制子组件在滚动方向上具有指定的尺寸。

指定 [itemExtent] 比让子组件自行确定尺寸更高效，因为滚动机制可以借助预先获知的子组件尺寸来节省开销，例如在滚动位置发生剧烈变化时。

另请参阅：

- [SliverFixedExtentList]，提供此属性时内部使用的 sliver。它会限制其盒模型子组件沿主轴方向具有指定的尺寸。
- [prototypeItem] 属性，允许强制子组件的尺寸与给定组件相同。
- [itemExtentBuilder] 属性，允许强制子组件的尺寸为回调返回的值。
  {@endtemplate}

### itemExtentBuilder

{@template flutter.widgets.list_view.itemExtentBuilder}
如果非空，会强制子组件具有构建器返回的对应尺寸。

指定 [itemExtentBuilder] 比让子组件自行确定尺寸更高效，因为滚动机制可以借助预先获知的子组件尺寸来节省开销，例如在滚动位置发生剧烈变化时。

在一帧的布局阶段中，此回调会被多次调用，以确定延迟加载过程应加载哪些项。

如果被要求构建一个索引超出现有范围的项尺寸，应返回 null。

与 [itemExtent] 或 [prototypeItem] 不同，此属性允许子组件具有不同的尺寸。

另请参阅：

- [SliverVariedExtentList]，提供此属性时内部使用的 sliver。它会限制其盒模型子组件沿主轴方向具有指定的尺寸。
- [itemExtent] 属性，允许强制子组件的尺寸为给定值。
- [prototypeItem] 属性，允许强制子组件的尺寸与给定组件相同。
  {@endtemplate}

### prototypeItem

{@template flutter.widgets.list_view.prototypeItem}
如果非空，会强制子组件在滚动方向上具有与给定组件相同的尺寸。

指定 [prototypeItem] 比让子组件自行确定尺寸更高效，因为滚动机制可以借助预先获知的子组件尺寸来节省开销，例如在滚动位置发生剧烈变化时。

另请参阅：

- [SliverPrototypeExtentList]，提供此属性时内部使用的 sliver。它会限制其盒模型子组件沿主轴方向具有与原型项相同的尺寸。
- [itemExtent] 属性，允许强制子组件的尺寸为给定值。
- [itemExtentBuilder] 属性，允许强制子组件的尺寸为回调返回的值。
  {@endtemplate}
