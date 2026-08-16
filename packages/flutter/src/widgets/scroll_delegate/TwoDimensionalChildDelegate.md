---
title: TwoDimensionalChildDelegate
slug: TwoDimensionalChildDelegate-class
---

一个为二维滚动提供子组件的委托。

[TwoDimensionalScrollView] 会惰性构建其盒状子组件，以避免创建比 [TwoDimensionalViewport] 中可见数量更多的子组件。它不是接收显式的子组件 [List]，而是通过 [TwoDimensionalChildDelegate] 接收子组件。

作为一个 ChangeNotifier，该委托允许子类（通常是 [RenderTwoDimensionalViewport] 的某个子类）在委托的某些方面发生变化时通知其监听器进行重建。当此委托上的 getter 或构建器所返回的值发生变化时，应调用 [notifyListeners]。这会向 [RenderTwoDimensionalViewport] 发出信号，表明需要重新查询这些 getter 和构建器，以更新视口中子组件的布局。

另请参阅：

- [TwoDimensionalChildBuilderDelegate]，此类的一个具体子类，按需惰性构建子组件。
- [TwoDimensionalChildListDelegate]，此类的一个具体子类，使用二维数组来布局子组件。

## 构造函数

### new

```dart
TwoDimensionalChildDelegate()
```

创建一个为二维滚动提供子组件的委托。

## 实例方法

### build

```dart
Widget? build(
  BuildContext context,
  covariant ChildVicinity vicinity,
)
```

返回具有给定 [ChildVicinity]（以 x、y 索引描述）的子组件。

子类必须实现此函数，并通常会将其子组件包裹在 [RepaintBoundary] 组件中。

此方法返回的值会被缓存。若要表明组件已发生变化，必须提供一个新的委托，且新委托的 [shouldRebuild] 方法必须返回 true。或者，调用 [notifyListeners] 也可以继续使用同一个委托。

### shouldRebuild

```dart
bool shouldRebuild(
  covariant TwoDimensionalChildDelegate oldDelegate,
)
```

每当提供了一个新的子组件委托实例时调用。

如果新实例所表示的信息与旧实例不同，该方法应返回 true，否则应返回 false。

如果该方法返回 false，[build] 调用可能会被优化掉。
