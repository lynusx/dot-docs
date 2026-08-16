---
title: TrackingScrollController
slug: TrackingScrollController-class
---

一个 [initialScrollOffset] 会跟踪其最近更新的 [ScrollPosition] 的 [ScrollController]。

此类可用于同步共享同一个 [TrackingScrollController] 的两个或多个惰性创建的滚动视图的滚动偏移量。它会跟踪最近更新的滚动位置，并将其作为自己的 `initialScrollOffset` 报告出来。

{@tool snippet}

在此示例中，每个 [PageView] 页面都包含一个 [ListView]，这三个 [ListView] 共享同一个 [TrackingScrollController]。在不同列表长度所允许的范围内，这三个列表视图的滚动偏移量将互相跟随。

```dart
PageView(
  children: <Widget>[
    ListView(
      controller: _trackingScrollController,
      children: List<Widget>.generate(100, (int i) => Text('page 0 item $i')).toList(),
    ),
    ListView(
      controller: _trackingScrollController,
      children: List<Widget>.generate(200, (int i) => Text('page 1 item $i')).toList(),
    ),
    ListView(
     controller: _trackingScrollController,
     children: List<Widget>.generate(300, (int i) => Text('page 2 item $i')).toList(),
    ),
  ],
)
```

{@end-tool}

在此示例中，`_trackingController` 由构建该组件树的有状态组件创建。

## 构造函数

### new

```dart
TrackingScrollController({
  double initialScrollOffset,
  bool keepScrollOffset,
  String? debugLabel,
  ScrollControllerCallback? onAttach,
  ScrollControllerCallback? onDetach,
})
```

创建一个滚动控制器，它会持续更新自己的 [initialScrollOffset]，使其与最近收到的滚动通知保持一致。

## 实例属性

### initialScrollOffset

override
无 setter
返回 [mostRecentlyUpdatedPosition] 的滚动偏移量；如果该值为 null，则返回传入构造函数的初始滚动偏移量。

另请参阅：

- [ScrollController.initialScrollOffset]，此属性重写的对象。

### mostRecentlyUpdatedPosition

无 setter
最后发生变化的 [ScrollPosition]。如果没有任何已附加的滚动位置，或尚未发生过任何滚动，或最后变化的那个 [ScrollPosition] 之后已被移除，则返回 null。
