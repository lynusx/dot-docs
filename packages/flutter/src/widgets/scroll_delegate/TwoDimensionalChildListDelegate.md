---
title: TwoDimensionalChildListDelegate
slug: TwoDimensionalChildListDelegate-class
---

一个使用显式二维数组为 [TwoDimensionalViewport] 提供子组件的委托。

一般来说，提前构建所有组件并不高效。更好的做法是使用 [TwoDimensionalChildBuilderDelegate]，或直接继承 [TwoDimensionalChildDelegate]，创建一个按需构建子组件的委托。

在以下场景中可以使用此类：子组件列表已提前明确知晓（理想情况下，这些子组件本身就是编译期常量），因此不会在每次创建委托本身时都重新构建；或者该数组很小，几乎始终可见（因此按需构建也没有额外收益）。

如果 [addRepaintBoundaries] 为 true（同样是默认值），给定 [children] 列表中的组件会自动被包裹在 [RepaintBoundary] 组件中。

对于 [TwoDimensionalViewport] 的每个 [ChildVicinity.yIndex] 和 [ChildVicinity.xIndex]，[children] 都通过 `children[vicinity.yIndex][vicinity.xIndex]` 的方式访问。

另请参阅：

- [TwoDimensionalChildBuilderDelegate]，使用构建器回调来构造子组件的委托。
- [SliverChildBuilderDelegate]，使用构建器回调在一维（而非二维）上构造子组件的委托。
- [SliverChildListDelegate]，持有一维（而非二维）显式子组件列表的委托。

## 构造函数

### new

```dart
TwoDimensionalChildListDelegate({
  bool addRepaintBoundaries = true,
  bool addAutomaticKeepAlives = true,
  required List<List<Widget>> children,
})
```

创建一个为 [TwoDimensionalScrollView] 提供子组件的委托。

[children] 和 [addRepaintBoundaries] 不能为 null。

## 实例属性

### addAutomaticKeepAlives

{@macro flutter.widgets.SliverChildBuilderDelegate.addAutomaticKeepAlives}

### addRepaintBoundaries

{@macro flutter.widgets.SliverChildBuilderDelegate.addRepaintBoundaries}

### children

要显示的组件。

此外，Flutter 中的 [Widget] 是不可变的，因此像 `someWidget.children.add(...)` 这样直接修改 [children]，或者将原始列表值的引用直接传给 [children] 参数，都会导致错误的行为。每当子组件列表发生修改时，都必须提供一个新的列表对象。

对于 [TwoDimensionalViewport] 的每个 [ChildVicinity.yIndex] 和 [ChildVicinity.xIndex]，[children] 都通过 `children[vicinity.yIndex][vicinity.xIndex]` 的方式访问。
