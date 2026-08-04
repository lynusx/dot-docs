---
title: RenderAbstractLayoutBuilderMixin
slug: RenderAbstractLayoutBuilderMixin-mixin
---

Generic mixin for [RenderObject]s created by an [AbstractLayoutBuilder] with the same `LayoutInfoType`.

Provides a [layoutCallback] implementation which, if needed, invokes [AbstractLayoutBuilder]'s builder callback.

Implementers can override the [layoutInfo] implementation with a value that is safe to access in [layoutCallback], which is called in [performLayout]. The default [layoutInfo] returns the incoming [Constraints].

This mixin replaces [RenderConstrainedLayoutBuilder].

## 实例属性

### layoutInfo
no setter
The information to invoke the [AbstractLayoutBuilder.builder] callback with.

This is typically the information that are only made available in [performLayout], which is inaccessible for regular [Builder] widget, such as the incoming [Constraints], which are the default value.

## 实例方法

### layoutCallback

```dart
void layoutCallback()
```

override
Invokes the builder callback supplied via [AbstractLayoutBuilder] and rebuilds the [AbstractLayoutBuilder]'s widget tree, if needed.

No further work will be done if [layoutInfo] has not changed since the last time this method was called, and [AbstractLayoutBuilder.updateShouldRebuild] returned `false` when the widget was rebuilt.

This method should typically be called as soon as possible in the class's [performLayout] implementation, before any layout work is done.

