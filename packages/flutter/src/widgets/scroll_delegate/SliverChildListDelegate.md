---
title: SliverChildListDelegate
slug: SliverChildListDelegate-class
---

一个使用显式列表为 sliver 提供子组件的委托。

许多 sliver 会惰性构建其盒状子组件，以避免创建比 [Viewport] 中可见数量更多的子组件。该委托使用显式列表提供子组件，这样做虽然方便，但削弱了惰性构建子组件所带来的好处。

一般来说，提前构建所有组件并不高效。更好的做法是使用 [SliverChildBuilderDelegate]，或直接继承 [SliverChildDelegate]，创建一个按需构建子组件的委托。

在以下场景中可以使用此类：子组件列表已提前明确知晓（理想情况下，这些子组件本身就是编译期常量），因此不会在每次创建委托本身时都重新构建；或者列表很小，几乎始终可见（因此按需构建也没有额外收益）。例如，对话框的主体内容可能同时满足这两个条件。

如果 [addAutomaticKeepAlives] 为 true（默认值），给定 [children] 列表中的组件会自动被包裹在 [AutomaticKeepAlive] 组件中；如果 [addRepaintBoundaries] 为 true（同样是默认值），则会被包裹在 [RepaintBoundary] 组件中。

## 无障碍访问（Accessibility）

[CustomScrollView] 要求其语义子组件使用 [IndexedSemantics] 进行标注。该委托默认通过将 `addSemanticIndexes` 参数设为 true 来完成这项工作。

如果在同一个滚动视图中使用了多个委托，默认情况下索引将不正确。此时可以使用 `semanticIndexOffset` 来偏移每个委托的语义索引，使索引保持单调递增。例如，如果一个滚动视图包含两个委托，其中第一个委托贡献语义的子组件有 10 个，那么第二个委托的子组件索引就应偏移 10。

在某些情况下，只有部分子组件应被标注语义索引。例如在 [ListView.separated()] 中，分隔符没有关联的索引。这可以通过提供一个 `semanticIndexCallback` 来实现，该回调对分隔符的索引返回 null，并将非分隔符的索引向下取整为原来的一半。

有关使用 `semanticIndexOffset` 和 `semanticIndexCallback` 的示例代码，请参阅 [SliverChildBuilderDelegate]。

另请参阅：

- [SliverChildBuilderDelegate]，使用构建器回调来构造子组件的委托。

## 构造函数

### new

```dart
SliverChildListDelegate(
  List<Widget> children, {
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  bool addSemanticIndexes = true,
  SemanticIndexCallback semanticIndexCallback =
      _kDefaultSemanticIndexCallback,
  int semanticIndexOffset = 0,
})
```

创建一个使用给定列表为 sliver 提供子组件的委托。

[children]、[addAutomaticKeepAlives]、[addRepaintBoundaries]、[addSemanticIndexes] 和 [semanticIndexCallback] 参数不能为 null。

如果子组件的顺序永远不会改变，可以考虑使用 const 构造函数 [SliverChildListDelegate.fixed]。

### fixed

```dart
const SliverChildListDelegate.fixed(
  List<Widget> children, {
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  bool addSemanticIndexes = true,
  SemanticIndexCallback semanticIndexCallback =
      _kDefaultSemanticIndexCallback,
  int semanticIndexOffset = 0,
})
```

创建该委托的常量版本，使用给定列表为 sliver 提供子组件。

如果子组件的顺序会发生变化，请考虑使用常规的 [SliverChildListDelegate] 构造函数。

[children]、[addAutomaticKeepAlives]、[addRepaintBoundaries]、[addSemanticIndexes] 和 [semanticIndexCallback] 参数不能为 null。

## 实例属性

### addAutomaticKeepAlives

{@macro flutter.widgets.SliverChildBuilderDelegate.addAutomaticKeepAlives}

### addRepaintBoundaries

{@macro flutter.widgets.SliverChildBuilderDelegate.addRepaintBoundaries}

### addSemanticIndexes

{@macro flutter.widgets.SliverChildBuilderDelegate.addSemanticIndexes}

### children

要显示的组件。

如果这个列表会被修改，通常明智的做法是为每个子组件设置一个 [Key]，这样框架就能将旧配置与新配置进行匹配，并保留底层的 render object。

此外，Flutter 中的 [Widget] 是不可变的，因此像 `someWidget.children.add(...)` 这样直接修改 [children]，或者将原始列表值的引用直接传给 [children] 参数，都会导致错误的行为。每当子组件列表发生修改时，都必须提供一个新的列表对象。

以下代码修正了上述问题。

```dart
class SomeWidgetState extends State<SomeWidget> {
  final List<Widget> _children = <Widget>[];

  void someHandler() {
    setState(() {
      // The key here allows Flutter to reuse the underlying render
      // objects even if the children list is recreated.
      _children.add(ChildWidget(key: UniqueKey()));
    });
  }

  @override
  Widget build(BuildContext context) {
    // Always create a new list of children as a Widget is immutable.
    return PageView(children: List<Widget>.of(_children));
  }
}
```

### semanticIndexCallback

{@macro flutter.widgets.SliverChildBuilderDelegate.semanticIndexCallback}

### semanticIndexOffset

{@macro flutter.widgets.SliverChildBuilderDelegate.semanticIndexOffset}
