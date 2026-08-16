---
title: SliverChildBuilderDelegate
slug: SliverChildBuilderDelegate-class
---

一个使用构建器（builder）回调为 sliver 提供子组件的委托。

许多 sliver 会惰性构建其盒状子组件，以避免创建比 [Viewport] 中可见数量更多的子组件。该委托使用 [NullableIndexedWidgetBuilder] 回调提供子组件，因此这些子组件甚至可以延迟到需要显示时才构建。

如果 [addAutomaticKeepAlives] 为 true（默认值），构建器回调返回的组件会自动被包裹在 [AutomaticKeepAlive] 组件中；如果 [addRepaintBoundaries] 为 true（同样是默认值），则会被包裹在 [RepaintBoundary] 组件中。

## 无障碍访问（Accessibility）

[CustomScrollView] 要求其语义子组件使用 [IndexedSemantics] 进行标注。该委托默认通过将 `addSemanticIndexes` 参数设为 true 来完成这项工作。

如果在同一个滚动视图中使用了多个委托，默认情况下索引将不正确。此时可以使用 `semanticIndexOffset` 来偏移每个委托的语义索引，使索引保持单调递增。例如，如果一个滚动视图包含两个委托，其中第一个委托贡献语义的子组件有 10 个，那么第二个委托的子组件索引就应偏移 10。

{@tool snippet}

以下示例代码展示了如何使用 `semanticIndexOffset` 来处理同一滚动视图中的多个委托。

```dart
CustomScrollView(
  semanticChildCount: 4,
  slivers: <Widget>[
    SliverGrid(
      gridDelegate: _gridDelegate,
      delegate: SliverChildBuilderDelegate(
        (BuildContext context, int index) {
           return const Text('...');
         },
         childCount: 2,
       ),
     ),
    SliverGrid(
      gridDelegate: _gridDelegate,
      delegate: SliverChildBuilderDelegate(
        (BuildContext context, int index) {
           return const Text('...');
         },
         childCount: 2,
         semanticIndexOffset: 2,
       ),
     ),
  ],
)
```

{@end-tool}

在某些情况下，只有部分子组件应被标注语义索引。例如在 [ListView.separated()] 中，分隔符没有关联的索引。这可以通过提供一个 `semanticIndexCallback` 来实现，该回调对分隔符的索引返回 null，并将非分隔符的索引向下取整为原来的一半。

{@tool snippet}

以下示例代码展示了如何使用 `semanticIndexCallback` 来处理仅对部分子节点标注语义索引的情况。此处在奇数索引处有一个不应带有语义索引的 [Spacer] 组件。

```dart
CustomScrollView(
  semanticChildCount: 5,
  slivers: <Widget>[
    SliverGrid(
      gridDelegate: _gridDelegate,
      delegate: SliverChildBuilderDelegate(
        (BuildContext context, int index) {
           if (index.isEven) {
             return const Text('...');
           }
           return const Spacer();
         },
         semanticIndexCallback: (Widget widget, int localIndex) {
           if (localIndex.isEven) {
             return localIndex ~/ 2;
           }
           return null;
         },
         childCount: 10,
       ),
     ),
  ],
)
```

{@end-tool}

另请参阅：

- [SliverChildListDelegate]，一个持有显式子组件列表的委托。
- [IndexedSemantics]，其中有手动为子节点标注语义索引的示例。

## 构造函数

### new

```dart
const SliverChildBuilderDelegate(
  NullableIndexedWidgetBuilder builder, {
  ChildIndexGetter? findChildIndexCallback,
  int? childCount,
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  bool addSemanticIndexes = true,
  SemanticIndexCallback semanticIndexCallback =
      _kDefaultSemanticIndexCallback,
  int semanticIndexOffset = 0,
})
```

创建一个使用给定构建器回调为 sliver 提供子组件的委托。

[builder]、[addAutomaticKeepAlives]、[addRepaintBoundaries]、[addSemanticIndexes] 和 [semanticIndexCallback] 参数不能为 null。

如果 [builder] 返回子组件的顺序会发生变化，请考虑提供一个 [findChildIndexCallback]。这可以让委托为之前位于不同索引处的子组件找到新的索引，从而将现有状态附加到新位置的 [Widget] 上。

## 实例属性

### addAutomaticKeepAlives

{@template flutter.widgets.SliverChildBuilderDelegate.addAutomaticKeepAlives}
是否将每个子组件包裹在一个 [AutomaticKeepAlive] 中。

通常，惰性布局的子组件会被包裹在 [AutomaticKeepAlive] 组件中，以便这些子组件在原本会因滚出屏幕而被垃圾回收时，能够使用 [KeepAliveNotification] 来保留自己的状态。

如果子组件将手动维护自身的 [KeepAlive] 状态，则必须禁用此功能（以及 [addRepaintBoundaries]）。如果预先得知没有任何子组件会尝试保持自身存活，禁用此功能也可能带来更高的效率。

默认值为 true。

{@tool dartpad}
本示例演示了如何结合使用 [AutomaticKeepAlive] 组件与 [AutomaticKeepAliveClientMixin]，以有选择地保留可滚动列表中各个条目的状态。

通常情况下，像 [ListView.builder] 这样惰性构建的列表中的组件，一旦离开可见区域就会被销毁，以维持性能。这意味着，除非显式加以保留，[StatefulWidget] 内部的任何状态都会丢失。

在本示例中，每个列表条目都是一个包含计数器和递增按钮的 [StatefulWidget]。为了保留部分条目（依据其索引）的状态，示例使用了 [AutomaticKeepAlive] 组件和 [AutomaticKeepAliveClientMixin]：

- 该条目 state 类中的 `wantKeepAlive` getter，对索引为偶数的条目返回 true，表示应保留其状态。
- 对于索引为奇数的条目，`wantKeepAlive` 返回 false，因此这些条目滚出可见区域时其状态不会被保留。

** See code in examples/api/lib/widgets/keep_alive/automatic_keep_alive.0.dart **
{@end-tool}

{@tool dartpad}
本示例演示了如何使用 [KeepAlive] 组件，在 [ListView] 中的各个列表条目滚出可见区域时保留其状态。

默认情况下，[ListView.builder] 只会让当前在视口中可见的组件保持存活。当某个条目滚出可见区域时，可能会被销毁以释放资源。如果不显式加以保留，这可能导致 [StatefulWidget] 的状态丢失。

在本示例中，列表中的每个条目都是一个维护着计数器的 [StatefulWidget]。点击“+”按钮会使计数器递增。为了有选择地保留状态，每个条目都被包裹在一个 [KeepAlive] 组件中，其 keepAlive 参数根据条目的索引设置：

- 对于索引为偶数的条目，`keepAlive: true`，因此即使滚出屏幕，其状态也会被保留。
- 对于索引为奇数的条目，`keepAlive: false`，因此一旦不再可见，其状态就会被丢弃。

** See code in examples/api/lib/widgets/keep_alive/keep_alive.0.dart **
{@end-tool}

- [AutomaticKeepAlive]，允许子树在惰性列表中请求保持存活。
- [AutomaticKeepAliveClientMixin]，一个为 [AutomaticKeepAlive] 的使用方提供便捷方法的 mixin，用于配合 [State] 子类使用。
- [KeepAlive]，用于标记某个子组件即使处于本会将其移除的惰性列表中，也需要保持存活。
  {@endtemplate}

### addRepaintBoundaries

{@template flutter.widgets.SliverChildBuilderDelegate.addRepaintBoundaries}
是否将每个子组件包裹在一个 [RepaintBoundary] 中。

通常，滚动容器中的子组件会被包裹在重绘边界（repaint boundary）中，这样在列表滚动时它们就无需重绘。如果子组件很容易重绘（例如纯色色块或一小段文本），不添加重绘边界、而是在滚动过程中始终重绘这些子组件，可能反而更高效。

默认值为 true。
{@endtemplate}

### addSemanticIndexes

{@template flutter.widgets.SliverChildBuilderDelegate.addSemanticIndexes}
是否将每个子组件包裹在一个 [IndexedSemantics] 中。

通常，滚动容器中的子组件必须标注语义索引，才能生成正确的无障碍播报内容。只有当索引已经由某个 [IndexedSemantics] 组件提供时，才应将此值设为 false。

默认值为 true。

另请参阅：

- [IndexedSemantics]，其中说明了如何手动提供语义索引。
  {@endtemplate}

### builder

调用以为该 sliver 构建子组件。

只会针对大于等于零、且（在 [childCount] 非 null 时）小于 [childCount] 的索引调用。

如果被要求为超出已有数量的索引构建组件，应返回 null。

如果 [childCount] 为 null，且 [builder] 始终提供一个零尺寸的组件（如 `Container()` 或 `SizedBox.shrink()`），可能会导致无限循环或内存耗尽。如果可能，请提供非零尺寸的子组件、从 [builder] 返回 null，或设置一个 [childCount]。

该委托会将此构建器返回的子组件包裹在 [RepaintBoundary] 组件中。

### childCount

该委托可提供的子组件总数。

如果为 null，子组件数量将由 [builder] 首次返回 null 时对应的最小索引决定。

如果 [childCount] 为 null，且 [builder] 始终提供一个零尺寸的组件（如 `Container()` 或 `SizedBox.shrink()`），可能会导致无限循环或内存耗尽。如果可能，请提供非零尺寸的子组件、从 [builder] 返回 null，或设置一个 [childCount]。

### findChildIndexCallback

{@template flutter.widgets.SliverChildBuilderDelegate.findChildIndexCallback}
在重新排序的情况下，调用以根据子组件的 key 找到其新的索引。

如果未提供此回调，当子组件构建器返回子组件的顺序发生变化时，某个子组件可能无法映射到其已有的 [RenderObject]，这可能导致状态丢失。

该回调应接受一个 [Key] 作为输入，并返回与该 key 关联的子元素的索引；如果未找到，则返回 null。
{@endtemplate}

### semanticIndexCallback

{@template flutter.widgets.SliverChildBuilderDelegate.semanticIndexCallback}
当 [addSemanticIndexes] 为 true 时使用的 [SemanticIndexCallback]。

默认为每个组件提供一个索引。
{@endtemplate}

### semanticIndexOffset

{@template flutter.widgets.SliverChildBuilderDelegate.semanticIndexOffset}
添加到此组件所生成语义索引上的初始偏移量。

默认值为零。
{@endtemplate}
