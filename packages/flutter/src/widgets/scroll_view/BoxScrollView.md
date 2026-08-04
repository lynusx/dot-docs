---
title: BoxScrollView
slug: BoxScrollView-class
---

A [ScrollView] that uses a single child layout model.

{@template flutter.widgets.BoxScroll.scrollBehaviour}
[ScrollView]s are often decorated with [Scrollbar]s and overscroll indicators, which are managed by the inherited [ScrollBehavior]. Placing a [ScrollConfiguration] above a ScrollView can modify these behaviors for that ScrollView, or can be managed app-wide by providing a ScrollBehavior to [MaterialApp.scrollBehavior] or [CupertinoApp.scrollBehavior].
{@endtemplate}

See also:

- [ListView], which is a [BoxScrollView] that uses a linear layout model.
- [GridView], which is a [BoxScrollView] that uses a 2D layout model.
- [CustomScrollView], which can combine multiple child layout models into a single scroll view.

## 构造函数

### new

```dart
const BoxScrollView({
  Key? key,
  Axis scrollDirection,
  bool reverse,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  bool shrinkWrap,
  EdgeInsetsGeometry? padding,
  double? cacheExtent,
  ScrollCacheExtent? scrollCacheExtent,
  int? semanticChildCount,
  DragStartBehavior dragStartBehavior,
  ScrollViewKeyboardDismissBehavior? keyboardDismissBehavior,
  String? restorationId,
  Clip clipBehavior,
  HitTestBehavior hitTestBehavior,
})
```

Creates a [ScrollView] uses a single child layout model.

If the [primary] argument is true, the [controller] must be null.

## 实例属性

### padding
The amount of space by which to inset the children.

## 实例方法

### buildChildLayout

```dart
Widget buildChildLayout(BuildContext context)
```

Subclasses should override this method to build the layout model.

