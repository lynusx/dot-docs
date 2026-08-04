---
title: BuildScope
slug: BuildScope-class
---

A class that determines the scope of a [BuildOwner.buildScope] operation.

The [BuildOwner.buildScope] method rebuilds all dirty [Element]s who share the same [Element.buildScope] as its `context` argument, and skips those with a different [Element.buildScope].

[Element]s by default have the same `buildScope` as their parents. Special [Element]s may override [Element.buildScope] to create an isolated build scope for its descendants. The [LayoutBuilder] widget, for example, establishes its own [BuildScope] such that no descendant [Element]s may rebuild prematurely until the incoming constraints are known.

## 构造函数

### new

```dart
BuildScope({VoidCallback? scheduleRebuild})
```

Creates a [BuildScope] with an optional [scheduleRebuild] callback.

## 实例属性

### scheduleRebuild
An optional [VoidCallback] that will be called when [Element]s in this [BuildScope] are marked as dirty for the first time.

This callback usually signifies that the [BuildOwner.buildScope] method must be called at a later time in this frame to rebuild dirty elements in this [BuildScope]. It will **not** be called if this scope is actively being built by [BuildOwner.buildScope], since the [BuildScope] will be clean when [BuildOwner.buildScope] returns.

