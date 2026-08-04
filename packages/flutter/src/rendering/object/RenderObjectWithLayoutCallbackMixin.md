---
title: RenderObjectWithLayoutCallbackMixin
slug: RenderObjectWithLayoutCallbackMixin-mixin
---

A mixin for managing [RenderObject] with a [layoutCallback], which will be invoked during this [RenderObject]'s layout process if scheduled using [scheduleLayoutCallback].

A layout callback is typically a callback that mutates the [RenderObject]'s render subtree during the [RenderObject]'s layout process. When an ancestor [RenderObject] chooses to skip laying out this [RenderObject] in its [performLayout] implementation (for example, for performance reasons, an [Overlay] may skip laying out an offstage [OverlayEntry] while keeping it in the tree), normally the [layoutCallback] will not be invoked because the [layout] method will not be called. This can be undesirable when the [layoutCallback] involves rebuilding dirty widgets (most notably, the [LayoutBuilder] widget). Unlike render subtrees, typically all dirty widgets (even off-screen ones) in a widget tree must be rebuilt. This mixin makes sure once scheduled, the [layoutCallback] method will be invoked even if it's skipped by an ancestor [RenderObject], unless this [RenderObject] has never been laid out.

Subclasses must not invoke the layout callback directly. Instead, call [runLayoutCallback] in the [performLayout] implementation.

See also:

- [LayoutBuilder] and [SliverLayoutBuilder], which use the mixin.

## 实例方法

### layoutCallback

```dart
void layoutCallback()
```

The layout callback to be invoked during [performLayout].

This method should not be invoked directly. Instead, call [runLayoutCallback] in the [performLayout] implementation. This callback will be invoked using [invokeLayoutCallback].

### runLayoutCallback

```dart
void runLayoutCallback()
```

Invokes [layoutCallback] with [invokeLayoutCallback].

This method must be called in [performLayout], typically as early as possible before any layout work is done, to avoid re-dirtying any child [RenderObject]s.

### scheduleLayoutCallback

```dart
void scheduleLayoutCallback()
```

Informs the framework that the layout callback has been updated and must be invoked again when this [RenderObject] is ready for layout, even when an ancestor [RenderObject] chooses to skip laying out this render subtree.

