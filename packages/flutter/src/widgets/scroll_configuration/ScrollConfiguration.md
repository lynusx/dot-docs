---
title: ScrollConfiguration
slug: ScrollConfiguration-class
---

Controls how [Scrollable] widgets behave in a subtree.

The scroll configuration determines the [ScrollPhysics] and viewport decorations used by descendants of [child].

## 构造函数

### new

```dart
const ScrollConfiguration({
  Key? key,
  required ScrollBehavior behavior,
  required Widget child,
})
```

Creates a widget that controls how [Scrollable] widgets behave in a subtree.

## 静态方法

### of

```dart
ScrollBehavior of(BuildContext context)
```

The [ScrollBehavior] for [Scrollable] widgets in the given [BuildContext].

If no [ScrollConfiguration] widget is in scope of the given `context`, a default [ScrollBehavior] instance is returned.

## 实例属性

### behavior
How [Scrollable] widgets that are descendants of [child] should behave.

