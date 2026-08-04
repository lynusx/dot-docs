---
title: RestorationScope
slug: RestorationScope-class
---

Creates a new scope for restoration IDs used by descendant widgets to claim [RestorationBucket]s.

{@template flutter.widgets.RestorationScope}
A restoration scope inserts a [RestorationBucket] into the widget tree, which descendant widgets can access via [RestorationScope.of]. It is uncommon for descendants to directly store data in this bucket. Instead, descendant widgets should consider storing their own restoration data in a child bucket claimed with [RestorationBucket.claimChild] from the bucket provided by this scope.
{@endtemplate}

The bucket inserted into the widget tree by this scope has been claimed from the surrounding [RestorationScope] using the provided [restorationId]. If the [RestorationScope] is moved to a different part of the widget tree under a different [RestorationScope], the bucket owned by this scope with all its children and the data contained in them is moved to the new scope as well.

This widget will not make a [RestorationBucket] available to descendants if [restorationId] is null or when there is no surrounding restoration scope to claim a bucket from. In this case, descendant widgets invoking [RestorationScope.of] will receive null as a return value indicating that no bucket is available for storing restoration data. This will turn off state restoration for the widget subtree.

See also:

- [RootRestorationScope], which inserts the root bucket provided by the [RestorationManager] into the widget tree and makes it accessible for descendants via [RestorationScope.of].
- [UnmanagedRestorationScope], which inserts a provided [RestorationBucket] into the widget tree and makes it accessible for descendants via [RestorationScope.of].
- [RestorationMixin], which may be used in [State] objects to manage the restoration data of a [StatefulWidget] instead of manually interacting with [RestorationScope]s and [RestorationBucket]s.
- [RestorationManager], which describes the basic concepts of state restoration in Flutter.

## 构造函数

### new

```dart
const RestorationScope({
  Key? key,
  required String? restorationId,
  required Widget child,
})
```

Creates a [RestorationScope].

Providing null as the [restorationId] turns off state restoration for the [child] and its descendants.

## 静态方法

### maybeOf

```dart
RestorationBucket? maybeOf(BuildContext context)
```

Returns the [RestorationBucket] inserted into the widget tree by the closest ancestor [RestorationScope] of `context`.

{@template flutter.widgets.restoration.RestorationScope.bucket_warning}
To avoid accidentally overwriting data already stored in the bucket by its owner, data should not be stored directly in the bucket returned by this method. Instead, consider claiming a child bucket from the returned bucket (via [RestorationBucket.claimChild]) and store the restoration data in that child.
{@endtemplate}

This method returns null if state restoration is turned off for this subtree.

Calling this method will create a dependency on the closest [RestorationScope] in the [context], if there is one.

See also:

- [RestorationScope.maybeOf], which is similar to this method, but asserts if no [RestorationScope] ancestor is found.

### of

```dart
RestorationBucket of(BuildContext context)
```

Returns the [RestorationBucket] inserted into the widget tree by the closest ancestor [RestorationScope] of `context`.

{@macro flutter.widgets.restoration.RestorationScope.bucket_warning}

This method will assert in debug mode and throw an exception in release mode if state restoration is turned off for this subtree.

Calling this method will create a dependency on the closest [RestorationScope] in the [context].

See also:

- [RestorationScope.maybeOf], which is similar to this method, but returns null if no [RestorationScope] ancestor is found.

## 实例属性

### child
The widget below this widget in the tree.

{@macro flutter.widgets.ProxyWidget.child}

### restorationId
The restoration ID used by this widget to obtain a child bucket from the surrounding [RestorationScope].

The child bucket obtained from the surrounding scope is made available to descendant widgets via [RestorationScope.of].

If this is null, [RestorationScope.of] invoked by descendants will return null which effectively turns off state restoration for this subtree.

