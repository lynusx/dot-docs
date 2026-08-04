---
title: PageStorage
slug: PageStorage-class
---

Establish a subtree in which widgets can opt into persisting states after being destroyed.

[PageStorage] is used to save and restore values that can outlive the widget. For example, when multiple pages are grouped in tabs, when a page is switched out, its widget is destroyed and its state is lost. By adding a [PageStorage] at the root and adding a [PageStorageKey] to each page, some of the page's state (e.g. the scroll position of a [Scrollable] widget) will be stored automatically in its closest ancestor [PageStorage], and restored when it's switched back.

Usually you don't need to explicitly use a [PageStorage], since it's already included in routes.

[PageStorageKey] is used by [Scrollable] if [ScrollController.keepScrollOffset] is enabled to save their [ScrollPosition]s. When more than one scrollable ([ListView], [SingleChildScrollView], [TextField], etc.) appears within the widget's closest ancestor [PageStorage] (such as within the same route), to save all of their positions independently, one must give each of them unique [PageStorageKey]s, or set the `keepScrollOffset` property of some such widgets to false to prevent saving.

{@tool dartpad}
This sample shows how to explicitly use a [PageStorage] to store the states of its children pages. Each page includes a scrollable list, whose position is preserved when switching between the tabs thanks to the help of [PageStorageKey].

** See code in examples/api/lib/widgets/page_storage/page_storage.0.dart **
{@end-tool}

See also:

- [ModalRoute], which includes this class.

## 构造函数

### new

```dart
const PageStorage({
  Key? key,
  required PageStorageBucket bucket,
  required Widget child,
})
```

Creates a widget that provides a storage bucket for its descendants.

## 静态方法

### maybeOf

```dart
PageStorageBucket? maybeOf(BuildContext context)
```

The [PageStorageBucket] from the closest instance of a [PageStorage] widget that encloses the given context.

Returns null if none exists.

Typical usage is as follows:

```dart
PageStorageBucket? bucket = PageStorage.of(context);
```

This method can be expensive (it walks the element tree).

See also:

- [PageStorage.of], which is similar to this method, but asserts if no [PageStorage] ancestor is found.

### of

```dart
PageStorageBucket of(BuildContext context)
```

The [PageStorageBucket] from the closest instance of a [PageStorage] widget that encloses the given context.

If no ancestor is found, this method will assert in debug mode, and throw an exception in release mode.

Typical usage is as follows:

```dart
PageStorageBucket bucket = PageStorage.of(context);
```

This method can be expensive (it walks the element tree).

See also:

- [PageStorage.maybeOf], which is similar to this method, but returns null if no [PageStorage] ancestor is found.

## 实例属性

### bucket
The page storage bucket to use for this subtree.

### child
The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}

