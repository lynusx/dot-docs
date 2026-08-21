---
title: FloatingActionButtonLocation
slug: FloatingActionButtonLocation-class
---

一个基于 [Scaffold] 的 [ScaffoldPrelayoutGeometry] 为 [FloatingActionButton] 定义位置的对象。

Flutter 为 Material Design 应用中常见的 [FloatingActionButton] 摆放位置提供了 [FloatingActionButtonLocation]。这些位置作为此类的静态成员提供。

## 浮动操作按钮的摆放位置

下列示意图展示了 FloatingActionButton 可用的摆放位置。

- [FloatingActionButtonLocation.centerDocked]：

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_center_docked.png)

- [FloatingActionButtonLocation.centerFloat]：

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_center_float.png)

- [FloatingActionButtonLocation.centerTop]：

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_center_top.png)

- [FloatingActionButtonLocation.endDocked]：

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_end_docked.png)

- [FloatingActionButtonLocation.endFloat]：

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_end_float.png)

- [FloatingActionButtonLocation.endTop]：

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_end_top.png)

- [FloatingActionButtonLocation.startDocked]：

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_start_docked.png)

- [FloatingActionButtonLocation.startFloat]：

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_start_float.png)

- [FloatingActionButtonLocation.startTop]：

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_start_top.png)

- [FloatingActionButtonLocation.miniCenterDocked]：

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_mini_center_docked.png)

- [FloatingActionButtonLocation.miniCenterFloat]：

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_mini_center_float.png)

- [FloatingActionButtonLocation.miniCenterTop]：

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_mini_center_top.png)

- [FloatingActionButtonLocation.miniEndDocked]：

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_mini_end_docked.png)

- [FloatingActionButtonLocation.miniEndFloat]：

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_mini_end_float.png)

- [FloatingActionButtonLocation.miniEndTop]：

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_mini_end_top.png)

- [FloatingActionButtonLocation.miniStartDocked]：

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_mini_start_docked.png)

- [FloatingActionButtonLocation.miniStartFloat]：

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_mini_start_float.png)

- [FloatingActionButtonLocation.miniStartTop]：

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_mini_start_top.png)

另请参阅：

- [FloatingActionButton]，通常显示在应用右下角的圆形按钮。
- [FloatingActionButtonAnimator]，用于让 [Scaffold.floatingActionButton] 从一个 [FloatingActionButtonLocation] 动画过渡到另一个。
- [ScaffoldPrelayoutGeometry]，[FloatingActionButtonLocation] 用它来确定 [FloatingActionButton] 的位置。

## 构造函数

### new

```dart
const FloatingActionButtonLocation()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可用于 const 表达式。

## 静态属性

### centerDocked

居中的 [FloatingActionButton]，悬浮在 [Scaffold.bottomNavigationBar] 上方，使浮动操作按钮的中心与底部导航栏的顶部对齐。

如果 [Scaffold.bottomNavigationBar] 的值是 [BottomAppBar]，该底部应用栏的形状可以包含一个"缺口"以容纳与之重叠的浮动操作按钮。

对于没有底部导航栏的应用，此位置不太可能有用。

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_center_docked.png)

### centerFloat

居中的 [FloatingActionButton]，悬浮在屏幕底部。

要放置迷你浮动操作按钮，请使用 [miniCenterFloat] 并将 [FloatingActionButton.mini] 设为 true。

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_center_float.png)

### centerTop

居中的 [FloatingActionButton]，悬浮在 [Scaffold.appBar] 与 [Scaffold.body] 的过渡区域上方。

对于没有顶部 [AppBar]、或在脚手架主体中自行使用 [SliverAppBar] 的应用，此位置不太可能有用。

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_center_top.png)

### endContained

末端对齐的 [FloatingActionButton]，悬浮在 [Scaffold.bottomNavigationBar] 上方，使浮动操作按钮与底部导航栏的中心对齐。

对于拥有 [BottomNavigationBar] 或非 Material 3 [BottomAppBar] 的应用，此位置不太可能有用。

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_end_contained.png)

### endDocked

末端对齐的 [FloatingActionButton]，悬浮在 [Scaffold.bottomNavigationBar] 上方，使浮动操作按钮的中心与底部导航栏的顶部对齐。

如果 [Scaffold.bottomNavigationBar] 的值是 [BottomAppBar]，该底部应用栏的形状可以包含一个"缺口"以容纳与之重叠的浮动操作按钮。

对于没有底部导航栏的应用，此位置不太可能有用。

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_end_docked.png)

### endFloat

末端对齐的 [FloatingActionButton]，悬浮在屏幕底部。

这是 Material 应用中 [FloatingActionButton] 的默认对齐方式。

要将浮动操作按钮与 [Scaffold.body] 中 [ListView] 里 [ListTile] 的 [ListTile.trailing] 插槽中的 [CircleAvatar] 对齐，请使用 [miniEndFloat] 并将 [FloatingActionButton.mini] 设为 true。

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_end_float.png)

### endTop

末端对齐的 [FloatingActionButton]，悬浮在 [Scaffold.appBar] 与 [Scaffold.body] 的过渡区域上方。

要将浮动操作按钮与 [Scaffold.body] 中 [ListView] 里 [ListTile] 的 [ListTile.trailing] 插槽中的 [CircleAvatar] 对齐，请使用 [miniEndTop] 并将 [FloatingActionButton.mini] 设为 true。

对于没有顶部 [AppBar]、或在脚手架主体中自行使用 [SliverAppBar] 的应用，此位置不太可能有用。

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_end_top.png)

### miniCenterDocked

居中的 [FloatingActionButton]，悬浮在 [Scaffold.bottomNavigationBar] 上方，使浮动操作按钮的中心与底部导航栏的顶部对齐；旨在配合将 [FloatingActionButton.mini] 设为 true 使用。

如果 [Scaffold.bottomNavigationBar] 的值是 [BottomAppBar]，该底部应用栏的形状可以包含一个"缺口"以容纳与之重叠的浮动操作按钮。

对于没有底部导航栏的应用，此位置不太可能有用。

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_mini_center_docked.png)

### miniCenterFloat

居中的 [FloatingActionButton]，悬浮在屏幕底部，针对迷你浮动操作按钮做了优化。

此设计旨在配合将 [FloatingActionButton.mini] 设为 true 使用，以便让浮动操作按钮看起来与 [FloatingActionButtonLocation.miniStartFloat] 和 [FloatingActionButtonLocation.miniEndFloat] 这两个位置水平对齐。

相较于 [FloatingActionButtonLocation.centerFloat]，使用此位置的浮动操作按钮会向下垂直移动 [kMiniButtonOffsetAdjustment]。

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_mini_center_float.png)

### miniCenterTop

居中的 [FloatingActionButton]，悬浮在 [Scaffold.appBar] 与 [Scaffold.body] 的过渡区域上方，旨在配合将 [FloatingActionButton.mini] 设为 true 使用。

对于没有顶部 [AppBar]、或在脚手架主体中自行使用 [SliverAppBar] 的应用，此位置不太可能有用。

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_mini_center_top.png)

### miniEndDocked

末端对齐的 [FloatingActionButton]，悬浮在 [Scaffold.bottomNavigationBar] 上方，使浮动操作按钮的中心与底部导航栏的顶部对齐，针对迷你浮动操作按钮做了优化。

要将浮动操作按钮与 [Scaffold.body] 中 [ListView] 里 [ListTile] 的 [ListTile.trailing] 插槽中的 [CircleAvatar] 对齐，请使用 [miniEndDocked] 并将 [FloatingActionButton.mini] 设为 true。

如果 [Scaffold.bottomNavigationBar] 的值是 [BottomAppBar]，该底部应用栏的形状可以包含一个"缺口"以容纳与之重叠的浮动操作按钮。

此设计旨在配合将 [FloatingActionButton.mini] 设为 true 使用，以便让浮动操作按钮看起来与 [Scaffold.body] 中 [ListView] 里 [ListTile] 的 [ListTile.trailing] 插槽中的 [CircleAvatar] 对齐。

对于没有底部导航栏的应用，此位置不太可能有用。

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_mini_end_docked.png)

### miniEndFloat

末端对齐的 [FloatingActionButton]，悬浮在屏幕底部，针对迷你浮动操作按钮做了优化。

此设计旨在配合将 [FloatingActionButton.mini] 设为 true 使用，以便让浮动操作按钮看起来与 [Scaffold.body] 中 [ListView] 里 [ListTile] 的 [ListTile.trailing] 插槽中的 [CircleAvatar] 对齐。

相较于 [FloatingActionButtonLocation.endFloat]，使用此位置的浮动操作按钮会在水平*和*垂直方向上各向边缘靠近 [kMiniButtonOffsetAdjustment]。

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_mini_end_float.png)

### miniEndTop

末端对齐的 [FloatingActionButton]，悬浮在 [Scaffold.appBar] 与 [Scaffold.body] 的过渡区域上方，针对迷你浮动操作按钮做了优化。

此设计旨在配合将 [FloatingActionButton.mini] 设为 true 使用，以便让浮动操作按钮看起来与 [Scaffold.body] 中 [ListView] 里 [ListTile] 的 [ListTile.trailing] 插槽中的 [CircleAvatar] 对齐。

对于没有顶部 [AppBar]、或在脚手架主体中自行使用 [SliverAppBar] 的应用，此位置不太可能有用。

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_mini_end_top.png)

### miniStartDocked

起始对齐的 [FloatingActionButton]，悬浮在 [Scaffold.bottomNavigationBar] 上方，使浮动操作按钮的中心与底部导航栏的顶部对齐，针对迷你浮动操作按钮做了优化。

如果 [Scaffold.bottomNavigationBar] 的值是 [BottomAppBar]，该底部应用栏的形状可以包含一个"缺口"以容纳与之重叠的浮动操作按钮。

此设计旨在配合将 [FloatingActionButton.mini] 设为 true 使用，以便让浮动操作按钮看起来与 [Scaffold.body] 中 [ListView] 里 [ListTile] 的 [ListTile.leading] 插槽中的 [CircleAvatar] 对齐。

对于没有底部导航栏的应用，此位置不太可能有用。

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_mini_start_docked.png)

### miniStartFloat

起始对齐的 [FloatingActionButton]，悬浮在屏幕底部，针对迷你浮动操作按钮做了优化。

此设计旨在配合将 [FloatingActionButton.mini] 设为 true 使用，以便让浮动操作按钮看起来与 [Scaffold.body] 中 [ListView] 里 [ListTile] 的 [ListTile.leading] 插槽中的 [CircleAvatar] 对齐。

相较于 [FloatingActionButtonLocation.startFloat]，使用此位置的浮动操作按钮会在水平*和*垂直方向上各向边缘靠近 [kMiniButtonOffsetAdjustment]。

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_mini_start_float.png)

### miniStartTop

起始对齐的 [FloatingActionButton]，悬浮在 [Scaffold.appBar] 与 [Scaffold.body] 的过渡区域上方，针对迷你浮动操作按钮做了优化。

此设计旨在配合将 [FloatingActionButton.mini] 设为 true 使用，以便让浮动操作按钮看起来与 [Scaffold.body] 中 [ListView] 里 [ListTile] 的 [ListTile.leading] 插槽中的 [CircleAvatar] 对齐。

对于没有顶部 [AppBar]、或在脚手架主体中自行使用 [SliverAppBar] 的应用，此位置不太可能有用。

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_mini_start_top.png)

### startDocked

起始对齐的 [FloatingActionButton]，悬浮在 [Scaffold.bottomNavigationBar] 上方，使浮动操作按钮的中心与底部导航栏的顶部对齐。

要将浮动操作按钮与 [Scaffold.body] 中 [ListView] 里 [ListTile] 的 [ListTile.leading] 插槽中的 [CircleAvatar] 对齐，请使用 [miniStartDocked] 并将 [FloatingActionButton.mini] 设为 true。

如果 [Scaffold.bottomNavigationBar] 的值是 [BottomAppBar]，该底部应用栏的形状可以包含一个"缺口"以容纳与之重叠的浮动操作按钮。

对于没有底部导航栏的应用，此位置不太可能有用。

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_start_docked.png)

### startFloat

起始对齐的 [FloatingActionButton]，悬浮在屏幕底部。

要将浮动操作按钮与 [Scaffold.body] 中 [ListView] 里 [ListTile] 的 [ListTile.leading] 插槽中的 [CircleAvatar] 对齐，请使用 [miniStartFloat] 并将 [FloatingActionButton.mini] 设为 true。

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_start_float.png)

### startTop

起始对齐的 [FloatingActionButton]，悬浮在 [Scaffold.appBar] 与 [Scaffold.body] 的过渡区域上方。

要将浮动操作按钮与 [Scaffold.body] 中 [ListView] 里 [ListTile] 的 [ListTile.leading] 插槽中的 [CircleAvatar] 对齐，请使用 [miniStartTop] 并将 [FloatingActionButton.mini] 设为 true。

对于没有顶部 [AppBar]、或在脚手架主体中自行使用 [SliverAppBar] 的应用，此位置不太可能有用。

![](https://flutter.github.io/assets-for-api-docs/assets/material/floating_action_button_location_start_top.png)

## 实例方法

### getOffset

```dart
Offset getOffset(ScaffoldPrelayoutGeometry scaffoldGeometry)
```

根据 [Scaffold] 的布局确定 [FloatingActionButton] 的位置。

此方法使用 [ScaffoldPrelayoutGeometry]，该对象是 [Scaffold] 在完成除 [FloatingActionButton] 之外所有可布局组件的布局后，在其布局阶段构造出来的。[Scaffold] 使用此方法返回的 [Offset] 来定位 [FloatingActionButton] 并完成自身布局。
