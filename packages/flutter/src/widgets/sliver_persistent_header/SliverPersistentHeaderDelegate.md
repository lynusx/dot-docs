---
title: SliverPersistentHeaderDelegate
slug: SliverPersistentHeaderDelegate-class
---

用于配置 [SliverPersistentHeader] 的 delegate。

## 构造函数

### new

```dart
const SliverPersistentHeaderDelegate()
```

抽象的 const 构造函数。该构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

## 实例属性

### maxExtent

无 setter
当头部在 viewport 顶部没有收缩时的大小。

该值必须等于或大于 [minExtent]。

该值在 delegate 的生命周期内不应发生变化，应完全基于传给该 delegate 的构造函数参数确定。参见 [shouldRebuild]：如果新的 delegate 会返回不同的值，该方法必须返回 true。

### minExtent

无 setter
当头部在 viewport 起始位置收缩时，允许达到的最小大小。

该值必须等于或小于 [maxExtent]。

该值在 delegate 的生命周期内不应发生变化，应完全基于传给该 delegate 的构造函数参数确定。参见 [shouldRebuild]：如果新的 delegate 会返回不同的值，该方法必须返回 true。

### showOnScreenConfiguration

无 setter
指定浮动头部和固定头部在响应 [RenderObject.showOnScreen] 调用时应如何表现。

默认值为 null。

### snapConfiguration

无 setter
指定浮动头部应如何以动画方式进入和离开视野。

如果该属性的值为 null，浮动头部就不会以动画方式归位。

该属性仅用于浮动头部（即 [SliverPersistentHeader.floating] 设为 true 的头部）。

默认值为 null。

### stretchConfiguration

无 setter
指定一个用于执行的 [AsyncCallback] 及其偏移量。

如果该属性的值为 null，则不会触发回调。

该属性仅用于可拉伸的头部（即 [SliverAppBar.stretch] 设为 true 的头部）。

默认值为 null。

### vsync

无 setter
用于在头部大小变化时执行动画的 [TickerProvider]。

如果该固定头部是浮动头部，且 [snapConfiguration] 或 [showOnScreenConfiguration] 不为 null，则该值不能为 null。

## 实例方法

### build

```dart
Widget build(
  BuildContext context,
  double shrinkOffset,
  bool overlapsContent,
)
```

放置在 [SliverPersistentHeader] 内的组件。

`context` 是该 sliver 的 [BuildContext]。

`shrinkOffset` 表示从 [maxExtent] 向 [minExtent] 方向的距离，代表该 sliver 当前已收缩的量。当 `shrinkOffset` 为零时，内容会以主轴上 [maxExtent] 的尺寸渲染。当 `shrinkOffset` 等于 [maxExtent] 与 [minExtent] 之差（一个正数）时，内容会以主轴上 [minExtent] 的尺寸渲染。`shrinkOffset` 始终是该范围内的一个正数。

`overlapsContent` 参数：如果后续的 sliver（如果有）会渲染在该 sliver 下方，则为 true；如果该 sliver 下方没有任何内容，则为 false。这个参数通常用于决定是否绘制阴影，以模拟该 sliver 悬浮在下方内容之上的效果。通常当 `shrinkOffset` 达到最大值时该参数为 true，其他情况下为 false，但这并非绝对保证。关于 `overlapsContent` 的值可能与 `shrinkOffset` 无关的示例，参见 [NestedScrollView]。

### shouldRebuild

```dart
bool shouldRebuild(
  covariant SliverPersistentHeaderDelegate oldDelegate,
)
```

该 delegate 与旧 delegate 相比是否有实质性差异。

如果该方法返回 false，即使 delegate 的实例发生了变化，头部也可能不会被重建。

如果 `oldDelegate` 与该对象在 [minExtent]、[maxExtent]、[snapConfiguration] 上会返回不同的值，或者对相同的参数调用 [build] 会返回实质上不同的组件树，该方法必须返回 true。
