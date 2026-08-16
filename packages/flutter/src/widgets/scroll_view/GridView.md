---
title: GridView
slug: GridView-class
---

可滚动的二维组件数组。

{@youtube 560 315 https://www.youtube.com/watch?v=bLOtZDTm4H8}

网格的主轴方向就是它滚动的方向（[scrollDirection]）。

最常用的网格布局是 [GridView.count]（创建交叉轴上固定数量瓦片的布局）和 [GridView.extent]（创建交叉轴最大尺寸受限的瓦片布局）。自定义的 [SliverGridDelegate] 可以生成任意的二维子组件排列方式，包括不对齐或重叠的排列。

要创建包含大量（或无限数量）子组件的网格，可使用 [GridView.builder] 构造函数，并为 [gridDelegate] 指定 [SliverGridDelegateWithFixedCrossAxisCount] 或 [SliverGridDelegateWithMaxCrossAxisExtent]。

要使用自定义的 [SliverChildDelegate]，请使用 [GridView.custom]。

要创建线性排列的子组件数组，请使用 [ListView]。

要控制滚动视图的初始滚动偏移量，可提供一个设置了 [ScrollController.initialScrollOffset] 属性的 [controller]。

## 迁移到 [CustomScrollView]

[GridView] 本质上是一个 [CustomScrollView]，其 [CustomScrollView.slivers] 属性中只包含单个 [SliverGrid]。

如果 [GridView] 已无法满足需求，例如滚动视图需要同时包含网格和列表，或者网格需要与 [SliverAppBar] 组合使用等，可以直接将代码从使用 [GridView] 移植为直接使用 [CustomScrollView]。

[GridView] 上的 [key]、[scrollDirection]、[reverse]、[controller]、[primary]、[physics] 和 [shrinkWrap] 属性可直接对应到 [CustomScrollView] 上同名的属性。

[CustomScrollView.slivers] 属性应是一个只包含单个 [SliverGrid] 的列表。

[GridView] 上的 [childrenDelegate] 属性对应 [SliverGrid.delegate] 属性，[GridView] 上的 [gridDelegate] 属性对应 [SliverGrid.gridDelegate] 属性。

[GridView]、[GridView.count] 和 [GridView.extent] 构造函数的 `children` 参数对应于将 [childrenDelegate] 设为使用同一参数的 [SliverChildListDelegate]。[GridView.builder] 构造函数的 `itemBuilder` 和 `childCount` 参数对应于将 [childrenDelegate] 设为使用匹配参数的 [SliverChildBuilderDelegate]。

[GridView.count] 和 [GridView.extent] 构造函数会创建自定义的网格代理，[SliverGrid] 上也有同名的构造函数以简化迁移：分别为 [SliverGrid.count] 和 [SliverGrid.extent]。

[padding] 属性对应于在 [CustomScrollView.slivers] 属性中放置一个 [SliverPadding]（而不是直接放网格本身），并让 [SliverGrid] 作为该 [SliverPadding] 的子组件。

一旦代码迁移到使用 [CustomScrollView]，就可以在 [CustomScrollView.slivers] 列表中添加其他 sliver，例如 [SliverList] 或 [SliverAppBar]。

{@macro flutter.widgets.ScrollView.PageStorage}

## 示例

{@tool snippet}
此示例演示了如何创建一个双列的 [GridView]。子组件之间的间距通过 `crossAxisSpacing` 和 `mainAxisSpacing` 属性设置。

![The GridView displays six children with different background colors arranged in two columns](https://flutter.github.io/assets-for-api-docs/assets/widgets/grid_view.png)

```dart
GridView.count(
  primary: false,
  padding: const EdgeInsets.all(20),
  crossAxisSpacing: 10,
  mainAxisSpacing: 10,
  crossAxisCount: 2,
  children: <Widget>[
    Container(
      padding: const EdgeInsets.all(8),
      color: Colors.teal[100],
      child: const Text("He'd have you all unravel at the"),
    ),
    Container(
      padding: const EdgeInsets.all(8),
      color: Colors.teal[200],
      child: const Text('Heed not the rabble'),
    ),
    Container(
      padding: const EdgeInsets.all(8),
      color: Colors.teal[300],
      child: const Text('Sound of screams but the'),
    ),
    Container(
      padding: const EdgeInsets.all(8),
      color: Colors.teal[400],
      child: const Text('Who scream'),
    ),
    Container(
      padding: const EdgeInsets.all(8),
      color: Colors.teal[500],
      child: const Text('Revolution is coming...'),
    ),
    Container(
      padding: const EdgeInsets.all(8),
      color: Colors.teal[600],
      child: const Text('Revolution, they...'),
    ),
  ],
)
```

{@end-tool}

{@tool snippet}
此示例展示了如何使用 [CustomScrollView] 和 [SliverGrid] 创建与上一个示例相同的网格。

![The CustomScrollView contains a SliverGrid that displays six children with different background colors arranged in two columns](https://flutter.github.io/assets-for-api-docs/assets/widgets/grid_view_custom_scroll.png)

```dart
CustomScrollView(
  primary: false,
  slivers: <Widget>[
    SliverPadding(
      padding: const EdgeInsets.all(20),
      sliver: SliverGrid.count(
        crossAxisSpacing: 10,
        mainAxisSpacing: 10,
        crossAxisCount: 2,
        children: <Widget>[
          Container(
            padding: const EdgeInsets.all(8),
            color: Colors.green[100],
            child: const Text("He'd have you all unravel at the"),
          ),
          Container(
            padding: const EdgeInsets.all(8),
            color: Colors.green[200],
            child: const Text('Heed not the rabble'),
          ),
          Container(
            padding: const EdgeInsets.all(8),
            color: Colors.green[300],
            child: const Text('Sound of screams but the'),
          ),
          Container(
            padding: const EdgeInsets.all(8),
            color: Colors.green[400],
            child: const Text('Who scream'),
          ),
          Container(
            padding: const EdgeInsets.all(8),
            color: Colors.green[500],
            child: const Text('Revolution is coming...'),
          ),
          Container(
            padding: const EdgeInsets.all(8),
            color: Colors.green[600],
            child: const Text('Revolution, they...'),
          ),
        ],
      ),
    ),
  ],
)
```

{@end-tool}

{@tool dartpad}
此示例展示了在列表和网格视图中实现选择功能的自定义方式。使用右上角的按钮（可能隐藏在 DEBUG 横幅下）可以在 [ListView] 和 [GridView] 之间切换。长按任意 [ListTile] 或 [GridTile] 即可启用选择模式。

** See code in examples/api/lib/widgets/scroll_view/list_view.0.dart **
{@end-tool}

{@tool dartpad}
此示例展示了自定义的 [SliverGridDelegate]。

** See code in examples/api/lib/widgets/scroll_view/grid_view.0.dart **
{@end-tool}

## 疑难排解

### 内边距

默认情况下，[GridView] 会自动为网格可滚动区域的边界添加内边距，以避免 [MediaQuery] 所指示的部分遮挡。要避免这种行为，可将 [padding] 属性覆盖为零。

{@tool snippet}
以下示例演示了如何使用 [MediaQuery.removePadding] 覆盖默认的顶部内边距。

```dart
Widget myWidget(BuildContext context) {
  return MediaQuery.removePadding(
    context: context,
    removeTop: true,
    child: GridView.builder(
      gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
        crossAxisCount: 3,
      ),
      itemCount: 300,
      itemBuilder: (BuildContext context, int index) {
        return Card(
          color: Colors.amber,
          child: Center(child: Text('$index')),
        );
      }
    ),
  );
}
```

{@end-tool}

另请参阅：

- [SingleChildScrollView]，具有单个子组件的可滚动组件。
- [ListView]，可滚动的线性组件列表。
- [PageView]，一个滚动列表，其中每个子组件的尺寸都与视口相同。
- [CustomScrollView]，使用 sliver 创建自定义滚动效果的可滚动组件。
- [SliverGridDelegateWithFixedCrossAxisCount]，创建交叉轴上固定数量瓦片布局的代理。
- [SliverGridDelegateWithMaxCrossAxisExtent]，创建交叉轴最大尺寸受限瓦片布局的代理。
- [ScrollNotification] 与 [NotificationListener]，可用于在不使用 [ScrollController] 的情况下监视滚动位置。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
GridView({
  Key? key,
  Axis scrollDirection,
  bool reverse,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  bool shrinkWrap,
  EdgeInsetsGeometry? padding,
  required SliverGridDelegate gridDelegate,
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  bool addSemanticIndexes = true,
  double? cacheExtent,
  ScrollCacheExtent? scrollCacheExtent,
  List<Widget> children = const <Widget>[],
  int? semanticChildCount,
  DragStartBehavior dragStartBehavior,
  Clip clipBehavior,
  ScrollViewKeyboardDismissBehavior? keyboardDismissBehavior,
  String? restorationId,
  HitTestBehavior hitTestBehavior,
})
```

创建具有自定义 [SliverGridDelegate] 的可滚动二维组件数组。

`addAutomaticKeepAlives` 参数对应 [SliverChildListDelegate.addAutomaticKeepAlives] 属性。`addRepaintBoundaries` 参数对应 [SliverChildListDelegate.addRepaintBoundaries] 属性。两者都不能为 null。

### builder

```dart
GridView.builder({
  Key? key,
  Axis scrollDirection,
  bool reverse,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  bool shrinkWrap,
  EdgeInsetsGeometry? padding,
  required SliverGridDelegate gridDelegate,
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

创建按需生成的可滚动二维组件数组。

此构造函数适用于包含大量（或无限数量）子组件的网格视图，因为构建器只会针对实际可见的子组件调用。

提供非空的 `itemCount` 能提升 [GridView] 估算最大滚动范围的能力。

`itemBuilder` 只会以大于或等于零且小于 `itemCount` 的索引调用。

{@macro flutter.widgets.ListView.builder.itemBuilder}

{@macro flutter.widgets.PageView.findChildIndexCallback}

[gridDelegate] 参数是必需的。

`addAutomaticKeepAlives` 参数对应 [SliverChildBuilderDelegate.addAutomaticKeepAlives] 属性。`addRepaintBoundaries` 参数对应 [SliverChildBuilderDelegate.addRepaintBoundaries] 属性。`addSemanticIndexes` 参数对应 [SliverChildBuilderDelegate.addSemanticIndexes] 属性。

### count

```dart
GridView.count({
  Key? key,
  Axis scrollDirection,
  bool reverse,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  bool shrinkWrap,
  EdgeInsetsGeometry? padding,
  required int crossAxisCount,
  double mainAxisSpacing = 0.0,
  double crossAxisSpacing = 0.0,
  double childAspectRatio = 1.0,
  double? mainAxisExtent,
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

创建在交叉轴上具有固定数量瓦片的可滚动二维组件数组。

使用 [SliverGridDelegateWithFixedCrossAxisCount] 作为 [gridDelegate]。

`addAutomaticKeepAlives` 参数对应 [SliverChildListDelegate.addAutomaticKeepAlives] 属性。`addRepaintBoundaries` 参数对应 [SliverChildListDelegate.addRepaintBoundaries] 属性。两者都不能为 null。

另请参阅：

- [SliverGrid.count]，[SliverGrid] 的等效构造函数。

### custom

```dart
const GridView.custom({
  Key? key,
  Axis scrollDirection,
  bool reverse,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  bool shrinkWrap,
  EdgeInsetsGeometry? padding,
  required SliverGridDelegate gridDelegate,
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

创建同时具有自定义 [SliverGridDelegate] 和自定义 [SliverChildDelegate] 的可滚动二维组件数组。

要使用 [IndexedWidgetBuilder] 回调来构建子组件，可以使用 [SliverChildBuilderDelegate]，或者使用 [GridView.builder] 构造函数。

### extent

```dart
GridView.extent({
  Key? key,
  Axis scrollDirection,
  bool reverse,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  bool shrinkWrap,
  EdgeInsetsGeometry? padding,
  required double maxCrossAxisExtent,
  double mainAxisSpacing = 0.0,
  double crossAxisSpacing = 0.0,
  double childAspectRatio = 1.0,
  double? mainAxisExtent,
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

创建每个瓦片交叉轴尺寸都受限的可滚动二维组件数组。

使用 [SliverGridDelegateWithMaxCrossAxisExtent] 作为 [gridDelegate]。

`addAutomaticKeepAlives` 参数对应 [SliverChildListDelegate.addAutomaticKeepAlives] 属性。`addRepaintBoundaries` 参数对应 [SliverChildListDelegate.addRepaintBoundaries] 属性。两者都不能为 null。

另请参阅：

- [SliverGrid.extent]，[SliverGrid] 的等效构造函数。

## 实例属性

### childrenDelegate

为 [GridView] 提供子组件的代理。

[GridView.custom] 构造函数允许你显式指定该代理。其他构造函数会创建一个包装给定子组件列表的 [childrenDelegate]。

### gridDelegate

控制 [GridView] 内子组件布局的代理。

[GridView]、[GridView.builder] 和 [GridView.custom] 构造函数允许你显式指定该代理。其他构造函数会隐式创建 [gridDelegate]。
