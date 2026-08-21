---
title: TabController
slug: TabController-class
---

协调 [TabBar] 与 [TabBarView] 之间的标签选择。

[index] 属性是选中标签的索引，[animation] 表示标签栏和标签栏视图当前的滚动位置。可以使用 [animateTo] 更改选中标签的索引。

构建 [TabBar] 或 [TabBarView] 的有状态组件可以创建一个 [TabController] 并直接共享它。

当 [TabBar] 和 [TabBarView] 没有方便的有状态祖先时，可以通过提供一个 [DefaultTabController] 继承型组件来共享 [TabController]。

{@animation 700 540 https://flutter.github.io/assets-for-api-docs/assets/material/tabs.mp4}

<callout-box>

此组件引入了一个带有 [AppBar] 和 [TabBar] 的 [Scaffold]。

```dart
class MyTabbedPage extends StatefulWidget {
  const MyTabbedPage({ super.key });
  @override
  State<MyTabbedPage> createState() => _MyTabbedPageState();
}

class _MyTabbedPageState extends State<MyTabbedPage> with SingleTickerProviderStateMixin {
  static const List<Tab> myTabs = <Tab>[
    Tab(text: 'LEFT'),
    Tab(text: 'RIGHT'),
  ];

  late TabController _tabController;

  @override
  void initState() {
    super.initState();
    _tabController = TabController(vsync: this, length: myTabs.length);
  }

 @override
 void dispose() {
   _tabController.dispose();
   super.dispose();
 }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        bottom: TabBar(
          controller: _tabController,
          tabs: myTabs,
        ),
      ),
      body: TabBarView(
        controller: _tabController,
        children: myTabs.map((Tab tab) {
          final String label = tab.text!.toLowerCase();
          return Center(
            child: Text(
              'This is the $label tab',
              style: const TextStyle(fontSize: 36),
            ),
          );
        }).toList(),
      ),
    );
  }
}
```

</callout-box>

<callout-box>

此示例展示了在使用 [DefaultTabController] 时，如何监听 [TabBar] 和 [TabBarView] 中的页面更新。

{@macro material_ui.dartpad_guide}

{@example /example/lib/tab_controller/tab_controller.1.dart#body}

</callout-box>

## 构造函数

### new

```dart
TabController({
  int initialIndex = 0,
  Duration? animationDuration,
  required int length,
  required TickerProvider vsync,
})
```

创建一个对象，用于管理 [TabBar] 和 [TabBarView] 所需的状态。

[length] 不能为负数。通常其值大于 1，即通常有两个或更多标签。[length] 必须与 [TabBar.tabs] 和 [TabBarView.children] 的长度一致。

给定 [length] 时，`initialIndex` 必须是有效的。如果 [length] 为 0，则 `initialIndex` 必须为 0（默认值）。

## 实例属性

### animation

无设置器
一个动画，其值表示 [TabBar] 选中标签指示器的当前位置，以及 [TabBar] 和 [TabBarView] 的滚动偏移量。

该动画的值范围从 0.0 到 [length] - 1.0。选中标签更改后，动画的值等于 [index]。该动画的值可以按 +/- 1.0 进行 [offset]（偏移），以反映 [TabBarView] 的拖动滚动。

如果此 [TabController] 已被释放，则返回空。

### animationDuration

无设置器
控制 TabController 和 TabBarView 动画的持续时间。

默认为 kTabScrollDuration。

### index

无设置器
当前选中标签的索引。

更改索引还会更新 [previousIndex]，将 [animation] 的值设置为该索引，将 [indexIsChanging] 重置为 false，并通知监听器。

要更改当前选中的标签并播放 [animation]，请使用 [animateTo]。

给定 [length] 时，[index] 的值必须是有效的。如果 [length] 为 0，则 [index] 也为 0。

### indexIsChanging

无设置器
当由于调用 [animateTo] 而正在从 [previousIndex] 动画过渡到 [index] 时，此值为 true。

在用户点击某个 [TabBar] 标签触发的 [animateTo] 动画期间，此值为 true。当 [offset] 因用户拖动（并"快速滑动"）[TabBarView] 而变化时，此值为 false。

### length

标签的总数。

通常大于 1。必须与 [TabBar.tabs] 和 [TabBarView.children] 的长度一致。

### offset

无设置器
[animation] 的值与 [index] 之间的差值。

该偏移量的值必须介于 -1.0 到 1.0 之间。

此属性通常由 [TabBarView] 在用户向左或向右拖动时设置。介于 -1.0 到 0.0 之间的值表示 TabBarView 已被向左拖动。同样，介于 0.0 到 1.0 之间的值表示 TabBarView 已被向右拖动。

### previousIndex

无设置器
先前选中标签的索引。

初始值与 [index] 相同。

## 实例方法

### animateTo

```dart
void animateTo(
  int value, {
  Duration? duration,
  Curve curve = Curves.ease,
})
```

立即设置 [index] 和 [previousIndex]，然后将 [animation] 从当前值播放到 [index]。

动画运行期间，[indexIsChanging] 为 true。动画完成后，[offset] 将变为 0.0。
