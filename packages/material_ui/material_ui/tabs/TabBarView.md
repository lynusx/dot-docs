---
title: TabBarView
slug: TabBarView-class
---

A page view that displays the widget which corresponds to the currently selected tab.

This widget is typically used in conjunction with a [TabBar].

Learn more about [TabBarView] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=POtoEH-5l40).

If a [TabController] is not provided, then there must be a [DefaultTabController] ancestor.

The tab controller's [TabController.length] must equal the length of the [children] list and the length of the [TabBar.tabs] list.

To see a sample implementation, visit the [TabController] documentation.

## 构造函数

### new

```dart
const TabBarView({
  super.key,
  required List<Widget> children,
  TabController? controller,
  ScrollPhysics? physics,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  double viewportFraction = 1.0,
  Clip clipBehavior = Clip.hardEdge,
})
```

Creates a page view with one child per tab.

The length of [children] must be the same as the [controller]'s length.

## 实例属性

### children

One widget per tab.

Its length must match the length of the [TabBar.tabs] list, as well as the [controller]'s [TabController.length].

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

Defaults to [Clip.hardEdge].

### controller

This widget's selection and animation state.

If [TabController] is not provided, then the value of [DefaultTabController.of] will be used.

### dragStartBehavior

{@macro flutter.widgets.scrollable.dragStartBehavior}

### physics

How the page view should respond to user input.

For example, determines how the page view continues to animate after the user stops dragging the page view.

The physics are modified to snap to page boundaries using [PageScrollPhysics] prior to being used.

Defaults to matching platform conventions.

### viewportFraction

{@macro flutter.widgets.pageview.viewportFraction}
