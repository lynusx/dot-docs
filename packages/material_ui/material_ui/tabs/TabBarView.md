---
title: TabBarView
slug: TabBarView-class
---

一个页面视图，用于显示与当前选中标签对应的组件。

此组件通常与 [TabBar] 搭配使用。

可以在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=POtoEH-5l40)上进一步了解 [TabBarView]。

如果未提供 [TabController]，则祖先节点中必须有一个 [DefaultTabController]。

标签控制器的 [TabController.length] 必须等于 [children] 列表的长度，也必须等于 [TabBar.tabs] 列表的长度。

要查看示例实现，请参阅 [TabController] 文档。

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

创建一个页面视图，每个标签对应一个子组件。

[children] 的长度必须与 [controller] 的长度相同。

## 实例属性

### children

每个标签对应一个组件。

其长度必须与 [TabBar.tabs] 列表的长度一致，也必须与 [controller] 的 [TabController.length] 一致。

### clipBehavior

{@macro cupertino_ui.Material.clipBehavior}

默认值为 [Clip.hardEdge]。

### controller

此组件的选中状态和动画状态。

如果未提供 [TabController]，则使用 [DefaultTabController.of] 的值。

### dragStartBehavior

{@macro flutter.widgets.scrollable.dragStartBehavior}

### physics

页面视图应如何响应用户输入。

例如，决定用户停止拖动页面视图后其如何继续进行动画。

在使用之前，会通过 [PageScrollPhysics] 修改这些物理特性，使其吸附到页面边界。

默认与平台惯例保持一致。

### viewportFraction

{@macro flutter.widgets.pageview.viewportFraction}
