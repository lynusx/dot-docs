---
title: CustomScrollView
slug: CustomScrollView-class
---

使用 [slivers] 创建自定义滚动效果的 [ScrollView]。

[CustomScrollView] 允许你直接提供 [slivers] 来创建各种滚动效果，例如列表、网格和可展开的标题栏。例如，要创建一个包含可展开应用栏、后接列表和网格的滚动视图，可使用一个包含三个 sliver 的列表：[SliverAppBar]、[SliverList] 和 [SliverGrid]。

这些 [slivers] 中的 [Widget] 必须生成 [RenderSliver] 对象。

要控制滚动视图的初始滚动偏移量，可提供一个设置了 [ScrollController.initialScrollOffset] 属性的 [controller]。

{@animation 400 376 https://flutter.github.io/assets-for-api-docs/assets/widgets/custom_scroll_view.mp4}

{@tool snippet}

以下示例代码展示了一个包含可伸缩固定应用栏、网格和无限列表的滚动视图。

```dart
CustomScrollView(
  slivers: <Widget>[
    const SliverAppBar(
      pinned: true,
      expandedHeight: 250.0,
      flexibleSpace: FlexibleSpaceBar(
        title: Text('Demo'),
      ),
    ),
    SliverGrid(
      gridDelegate: const SliverGridDelegateWithMaxCrossAxisExtent(
        maxCrossAxisExtent: 200.0,
        mainAxisSpacing: 10.0,
        crossAxisSpacing: 10.0,
        childAspectRatio: 4.0,
      ),
      delegate: SliverChildBuilderDelegate(
        (BuildContext context, int index) {
          return Container(
            alignment: Alignment.center,
            color: Colors.teal[100 * (index % 9)],
            child: Text('Grid Item $index'),
          );
        },
        childCount: 20,
      ),
    ),
    SliverFixedExtentList(
      itemExtent: 50.0,
      delegate: SliverChildBuilderDelegate(
        (BuildContext context, int index) {
          return Container(
            alignment: Alignment.center,
            color: Colors.lightBlue[100 * (index % 9)],
            child: Text('List Item $index'),
          );
        },
      ),
    ),
  ],
)
```

{@end-tool}

{@tool dartpad}
默认情况下，如果在像 [ListView] 或 [CustomScrollView] 这样的滚动容器"顶部"插入项目，顶部项目及其下方的所有项目都会向下滚动。在某些应用中，更希望列表顶部只是向上生长，而不改变滚动位置。此示例演示了如何用一个包含两个 [SliverList] 子组件的 [CustomScrollView] 实现这一效果，将 [CustomScrollView.center] 设置为底部 SliverList 的 key。顶部的 SliverList 会向上生长，底部的 SliverList 会向下生长。

** See code in examples/api/lib/widgets/scroll_view/custom_scroll_view.1.dart **
{@end-tool}

## 无障碍功能

[CustomScrollView] 可以让 Talkback/VoiceOver 在滚动状态发生变化时向用户播报提示。例如，在 Android 上，播报内容可能是"正在显示第 1 项到第 10 项，共 23 项"。要生成这样的播报，滚动视图需要三项信息：

- 第一个可见子组件的索引。
- 子组件的总数。
- 可见子组件的总数。

最后一项可以由框架精确计算得出，但前两项必须由用户提供。大多数高级滚动组件会自动提供这些信息。例如，[ListView] 会自动为每个子组件提供语义索引，并将语义子组件数量设置为列表的长度。

为了确定可见索引，滚动视图需要一种方式将每个可滚动项目生成的语义信息与语义索引关联起来。这可以通过将子组件包裹在 [IndexedSemantics] 中来实现。

这个语义索引不一定与组件在可滚动容器中的索引相同，因为有些组件可能不提供语义信息。以 [ListView.separated] 为例：每隔一个组件就是一个没有语义信息的分隔符。在这种情况下，只有序号为奇数的组件才有语义索引（等于 index ~/ 2）。此外，在这个例子中，子组件的总数将是组件数量的一半。（[ListView.separated] 构造函数会自动处理这一点；这里仅作为示例说明。）

可见子组件的总数可以通过构造函数参数 `semanticChildCount` 提供。这个值应当始终与包裹在 [IndexedSemantics] 中的组件数量相同。

{@macro flutter.widgets.ScrollView.PageStorage}

另请参阅：

- [SliverList]，显示子组件线性列表的 sliver。
- [SliverFixedExtentList]，一种效率更高的 sliver，显示沿滚动轴方向具有相同尺寸的子组件线性列表。
- [SliverGrid]，显示子组件二维数组的 sliver。
- [SliverPadding]，在另一个 sliver 周围添加空白间距的 sliver。
- [SliverAppBar]，显示可随滚动视图滚动而展开和浮动的标题栏的 sliver。
- [ScrollNotification] 与 [NotificationListener]，可用于在不使用 [ScrollController] 的情况下监视滚动位置。
- [IndexedSemantics]，允许为子组件列表标注索引以支持滚动播报。

## 构造函数

### new

```dart
const CustomScrollView({
  Key? key,
  Axis scrollDirection,
  bool reverse,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  ScrollBehavior? scrollBehavior,
  bool shrinkWrap,
  Key? center,
  double anchor,
  double? cacheExtent,
  ScrollCacheExtent? scrollCacheExtent,
  SliverPaintOrder paintOrder,
  List<Widget> slivers = const <Widget>[],
  int? semanticChildCount,
  DragStartBehavior dragStartBehavior,
  ScrollViewKeyboardDismissBehavior? keyboardDismissBehavior,
  String? restorationId,
  Clip clipBehavior,
  HitTestBehavior hitTestBehavior,
})
```

创建使用 slivers 生成自定义滚动效果的 [ScrollView]。

关于这些参数的更多细节，请参阅 [ScrollView] 构造函数。

## 实例属性

### slivers

放置在视口内的 sliver。

## 什么是 sliver？

> _**sliver**（名词）：某物的一小片、薄片。_

_sliver_ 是由 [RenderSliver] 子类支撑的组件，即实现了使用 [SliverConstraints] 和 [SliverGeometry] 的约束/几何协议的组件。

这与由 [RenderBox] 子类支撑的组件不同，后者分别使用 [BoxConstraints] 和 [Size]，被称为盒模型组件（box widget）。（像 [Container]、[Row] 和 [SizedBox] 这样的组件都是盒模型组件。）

盒模型要简单得多（实现了一个简单的二维笛卡尔布局系统），而 sliver 则强大得多，专为单轴滚动场景优化。

sliver 由视口（也称为滚动视图）承载，其中最典型的就是 [CustomScrollView]。

## sliver 示例

Flutter 框架内置了许多 sliver 组件，也可以按照相同方式创建自定义组件。按照惯例，sliver 组件的名称始终以 `Sliver` 前缀开头，并总是用于名为 `sliver` 或 `slivers` 的属性（相对地，`child` 和 `children` 用于盒模型组件）。

sliver 领域特有的组件示例包括：

- [SliverList]，延迟加载的可变尺寸盒模型组件列表。
- [SliverFixedExtentList]，延迟加载的盒模型组件列表，所有组件被强制设为相同高度。
- [SliverPrototypeExtentList]，延迟加载的盒模型组件列表，所有组件被强制设为与给定原型组件相同的高度。
- [SliverGrid]，延迟加载的盒模型组件网格。
- [SliverAnimatedList] 和 [SliverAnimatedGrid]，[SliverList] 和 [SliverGrid] 的动画版本。
- [SliverFillRemaining]，一个填充滚动视图中所有剩余空间的组件，并在该空间内布局一个盒模型组件。
- [SliverFillViewport]，一个将盒模型组件列表逐个布局的组件，每个组件的尺寸都调整为适应整个视口。
- [SliverPersistentHeader]，实现固定和浮动标题栏的 sliver，例如用于实现 [SliverAppBar]。
- [SliverToBoxAdapter]，包装盒模型组件的 sliver。

常见盒模型组件的 sliver 变体示例包括：

- [SliverOpacity]、[SliverAnimatedOpacity] 和 [SliverFadeTransition]，分别是 [Opacity]、[AnimatedOpacity] 和 [FadeTransition] 的 sliver 版本。
- [SliverIgnorePointer]，[IgnorePointer] 的 sliver 版本。
- [SliverLayoutBuilder]，[LayoutBuilder] 的 sliver 版本。
- [SliverOffstage]，[Offstage] 的 sliver 版本。
- [SliverPadding]，[Padding] 的 sliver 版本。
- [SliverReorderableList]，[ReorderableList] 的 sliver 版本
- [SliverSafeArea]，[SafeArea] 的 sliver 版本。
- [SliverVisibility]，[Visibility] 的 sliver 版本。

## sliver 相对于盒模型的优势

sliver 协议（[SliverConstraints] 和 [SliverGeometry]）支持实现各种 _滚动效果_，例如浮动应用栏、随滚动展开和收缩的组件、仅在所属分区的子组件可见时才固定的分区标题等。

{@youtube 560 315 https://www.youtube.com/watch?v=Mz3kHQxBjGg}

## 混合使用 sliver 与盒模型组件

一般来说，sliver 总是需要包裹盒模型组件才能实际渲染出内容（例如，[Text] 或 [Container] 就没有对应的 sliver 版本）；sliver 这部分主要负责的是这些盒模型组件在视口中（即滚动时）应如何布局。

通常，将盒模型组件融入 sliver 环境最简单的方法是使用 [SliverList]（或者使用 [ListView]，它是 [CustomScrollView] 与 [SliverList] 的便捷组合）。在极少数情况下，例如需要在两个 [SliverGrid] 之间插入一个 [Divider] 组件，可以使用 [SliverToBoxAdapter] 来包裹盒模型组件。

## 性能考量

由于滚动视图的目的就是滚动，滚动视图往往会包含比屏幕上任意时刻实际渲染的内容更多的内容。

为了提升滚动视图的性能，内容可以渲染在 _延迟加载_ 组件中，特别是 [SliverList] 和 [SliverGrid]（以及它们的变体，如 [SliverFixedExtentList] 和 [SliverAnimatedGrid]）。这些组件确保只有其子组件列表中实际可见的部分才会被构建、布局和绘制。

[ListView] 和 [GridView] 组件提供了一种便捷的方式，分别将 [CustomScrollView] 与 [SliverList] 或 [SliverGrid] 组合在一起。
