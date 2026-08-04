---
title: SliverChildBuilderDelegate
slug: SliverChildBuilderDelegate-class
---

A delegate that supplies children for slivers using a builder callback.

Many slivers lazily construct their box children to avoid creating more children than are visible through the [Viewport]. This delegate provides children using a [NullableIndexedWidgetBuilder] callback, so that the children do not even have to be built until they are displayed.

The widgets returned from the builder callback are automatically wrapped in [AutomaticKeepAlive] widgets if [addAutomaticKeepAlives] is true (the default) and in [RepaintBoundary] widgets if [addRepaintBoundaries] is true (also the default).

## Accessibility

The [CustomScrollView] requires that its semantic children are annotated using [IndexedSemantics]. This is done by default in the delegate with the `addSemanticIndexes` parameter set to true.

If multiple delegates are used in a single scroll view, then the indexes will not be correct by default. The `semanticIndexOffset` can be used to offset the semantic indexes of each delegate so that the indexes are monotonically increasing. For example, if a scroll view contains two delegates where the first has 10 children contributing semantics, then the second delegate should offset its children by 10.

{@tool snippet}

This sample code shows how to use `semanticIndexOffset` to handle multiple delegates in a single scroll view.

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

In certain cases, only a subset of child widgets should be annotated with a semantic index. For example, in [ListView.separated()] the separators do not have an index associated with them. This is done by providing a `semanticIndexCallback` which returns null for separators indexes and rounds the non-separator indexes down by half.

{@tool snippet}

This sample code shows how to use `semanticIndexCallback` to handle annotating a subset of child nodes with a semantic index. There is a [Spacer] widget at odd indexes which should not have a semantic index.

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

See also:

- [SliverChildListDelegate], which is a delegate that has an explicit list of children.
- [IndexedSemantics], for an example of manually annotating child nodes with semantic indexes.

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

Creates a delegate that supplies children for slivers using the given builder callback.

The [builder], [addAutomaticKeepAlives], [addRepaintBoundaries], [addSemanticIndexes], and [semanticIndexCallback] arguments must not be null.

If the order in which [builder] returns children ever changes, consider providing a [findChildIndexCallback]. This allows the delegate to find the new index for a child that was previously located at a different index to attach the existing state to the [Widget] at its new location.

## 实例属性

### addAutomaticKeepAlives
{@template flutter.widgets.SliverChildBuilderDelegate.addAutomaticKeepAlives}
Whether to wrap each child in an [AutomaticKeepAlive].

Typically, lazily laid out children are wrapped in [AutomaticKeepAlive] widgets so that the children can use [KeepAliveNotification]s to preserve their state when they would otherwise be garbage collected off-screen.

This feature (and [addRepaintBoundaries]) must be disabled if the children are going to manually maintain their [KeepAlive] state. It may also be more efficient to disable this feature if it is known ahead of time that none of the children will ever try to keep themselves alive.

Defaults to true.

{@tool dartpad}
This sample demonstrates how to use the [AutomaticKeepAlive] widget in combination with the [AutomaticKeepAliveClientMixin] to selectively preserve the state of individual items in a scrollable list.

Normally, widgets in a lazily built list like [ListView.builder] are disposed of when they leave the visible area to maintain performance. This means that any state inside a [StatefulWidget] would be lost unless explicitly preserved.

In this example, each list item is a [StatefulWidget] that includes a counter and an increment button. To preserve the state of selected items (based on their index), the [AutomaticKeepAlive] widget and [AutomaticKeepAliveClientMixin] are used:

- The `wantKeepAlive` getter in the item’s state class returns true for even-indexed items, indicating that their state should be preserved.
- For odd-indexed items, `wantKeepAlive` returns false, so their state is not preserved when scrolled out of view.

** See code in examples/api/lib/widgets/keep_alive/automatic_keep_alive.0.dart **
{@end-tool}

{@tool dartpad}
This sample demonstrates how to use the [KeepAlive] widget to preserve the state of individual list items in a [ListView] when they are scrolled out of view.

By default, [ListView.builder] only keeps the widgets currently visible in the viewport alive. When an item scrolls out of view, it may be disposed to free up resources. This can cause the state of [StatefulWidget]s to be lost if not explicitly preserved.

In this example, each item in the list is a [StatefulWidget] that maintains a counter. Tapping the "+" button increments the counter. To selectively preserve the state, each item is wrapped in a [KeepAlive] widget, with the keepAlive parameter set based on the item’s index:

- For even-indexed items, `keepAlive: true`, so their state is preserved even when scrolled off-screen.
- For odd-indexed items, `keepAlive: false`, so their state is discarded when they are no longer visible.

** See code in examples/api/lib/widgets/keep_alive/keep_alive.0.dart **
{@end-tool}

- [AutomaticKeepAlive], which allows subtrees to request to be kept alive in lazy lists.
- [AutomaticKeepAliveClientMixin], which is a mixin with convenience methods for clients of [AutomaticKeepAlive]. Used with [State] subclasses.
- [KeepAlive] which marks a child as needing to stay alive even when it's in a lazy list that would otherwise remove it.
{@endtemplate}

### addRepaintBoundaries
{@template flutter.widgets.SliverChildBuilderDelegate.addRepaintBoundaries}
Whether to wrap each child in a [RepaintBoundary].

Typically, children in a scrolling container are wrapped in repaint boundaries so that they do not need to be repainted as the list scrolls. If the children are easy to repaint (e.g., solid color blocks or a short snippet of text), it might be more efficient to not add a repaint boundary and instead always repaint the children during scrolling.

Defaults to true.
{@endtemplate}

### addSemanticIndexes
{@template flutter.widgets.SliverChildBuilderDelegate.addSemanticIndexes}
Whether to wrap each child in an [IndexedSemantics].

Typically, children in a scrolling container must be annotated with a semantic index in order to generate the correct accessibility announcements. This should only be set to false if the indexes have already been provided by an [IndexedSemantics] widget.

Defaults to true.

See also:

- [IndexedSemantics], for an explanation of how to manually provide semantic indexes.
{@endtemplate}

### builder
Called to build children for the sliver.

Will be called only for indices greater than or equal to zero and less than [childCount] (if [childCount] is non-null).

Should return null if asked to build a widget with a greater index than exists.

May result in an infinite loop or run out of memory if [childCount] is null and the [builder] always provides a zero-size widget (such as `Container()` or `SizedBox.shrink()`). If possible, provide children with non-zero size, return null from [builder], or set a [childCount].

The delegate wraps the children returned by this builder in [RepaintBoundary] widgets.

### childCount
The total number of children this delegate can provide.

If null, the number of children is determined by the least index for which [builder] returns null.

May result in an infinite loop or run out of memory if [childCount] is null and the [builder] always provides a zero-size widget (such as `Container()` or `SizedBox.shrink()`). If possible, provide children with non-zero size, return null from [builder], or set a [childCount].

### findChildIndexCallback
{@template flutter.widgets.SliverChildBuilderDelegate.findChildIndexCallback}
Called to find the new index of a child based on its key in case of reordering.

If not provided, a child widget may not map to its existing [RenderObject] when the order of children returned from the children builder changes. This may result in state-loss.

This callback should take an input [Key], and it should return the index of the child element with that associated key, or null if not found.
{@endtemplate}

### semanticIndexCallback
{@template flutter.widgets.SliverChildBuilderDelegate.semanticIndexCallback}
A [SemanticIndexCallback] which is used when [addSemanticIndexes] is true.

Defaults to providing an index for each widget.
{@endtemplate}

### semanticIndexOffset
{@template flutter.widgets.SliverChildBuilderDelegate.semanticIndexOffset}
An initial offset to add to the semantic indexes generated by this widget.

Defaults to zero.
{@endtemplate}

