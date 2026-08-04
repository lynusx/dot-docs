---
title: SliverChildListDelegate
slug: SliverChildListDelegate-class
---

A delegate that supplies children for slivers using an explicit list.

Many slivers lazily construct their box children to avoid creating more children than are visible through the [Viewport]. This delegate provides children using an explicit list, which is convenient but reduces the benefit of building children lazily.

In general building all the widgets in advance is not efficient. It is better to create a delegate that builds them on demand using [SliverChildBuilderDelegate] or by subclassing [SliverChildDelegate] directly.

This class is provided for the cases where either the list of children is known well in advance (ideally the children are themselves compile-time constants, for example), and therefore will not be built each time the delegate itself is created, or the list is small, such that it's likely always visible (and thus there is nothing to be gained by building it on demand). For example, the body of a dialog box might fit both of these conditions.

The widgets in the given [children] list are automatically wrapped in [AutomaticKeepAlive] widgets if [addAutomaticKeepAlives] is true (the default) and in [RepaintBoundary] widgets if [addRepaintBoundaries] is true (also the default).

## Accessibility

The [CustomScrollView] requires that its semantic children are annotated using [IndexedSemantics]. This is done by default in the delegate with the `addSemanticIndexes` parameter set to true.

If multiple delegates are used in a single scroll view, then the indexes will not be correct by default. The `semanticIndexOffset` can be used to offset the semantic indexes of each delegate so that the indexes are monotonically increasing. For example, if a scroll view contains two delegates where the first has 10 children contributing semantics, then the second delegate should offset its children by 10.

In certain cases, only a subset of child widgets should be annotated with a semantic index. For example, in [ListView.separated()] the separators do not have an index associated with them. This is done by providing a `semanticIndexCallback` which returns null for separators indexes and rounds the non-separator indexes down by half.

See [SliverChildBuilderDelegate] for sample code using `semanticIndexOffset` and `semanticIndexCallback`.

See also:

- [SliverChildBuilderDelegate], which is a delegate that uses a builder callback to construct the children.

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

Creates a delegate that supplies children for slivers using the given list.

The [children], [addAutomaticKeepAlives], [addRepaintBoundaries], [addSemanticIndexes], and [semanticIndexCallback] arguments must not be null.

If the order of children never changes, consider using the constant [SliverChildListDelegate.fixed] constructor.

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

Creates a constant version of the delegate that supplies children for slivers using the given list.

If the order of the children will change, consider using the regular [SliverChildListDelegate] constructor.

The [children], [addAutomaticKeepAlives], [addRepaintBoundaries], [addSemanticIndexes], and [semanticIndexCallback] arguments must not be null.

## 实例属性

### addAutomaticKeepAlives
{@macro flutter.widgets.SliverChildBuilderDelegate.addAutomaticKeepAlives}

### addRepaintBoundaries
{@macro flutter.widgets.SliverChildBuilderDelegate.addRepaintBoundaries}

### addSemanticIndexes
{@macro flutter.widgets.SliverChildBuilderDelegate.addSemanticIndexes}

### children
The widgets to display.

If this list is going to be mutated, it is usually wise to put a [Key] on each of the child widgets, so that the framework can match old configurations to new configurations and maintain the underlying render objects.

Also, a [Widget] in Flutter is immutable, so directly modifying the [children] such as `someWidget.children.add(...)` or passing a reference of the original list value to the [children] parameter will result in incorrect behaviors. Whenever the children list is modified, a new list object must be provided.

The following code corrects the problem mentioned above.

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

