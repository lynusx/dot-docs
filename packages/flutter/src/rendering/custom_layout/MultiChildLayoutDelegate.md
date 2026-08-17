---
title: MultiChildLayoutDelegate
slug: MultiChildLayoutDelegate-class
---

控制多个子组件布局的委托。

与 [CustomMultiChildLayout]（widgets 库中）和 [RenderCustomMultiChildLayoutBox]（rendering 库中）配合使用。

委托必须是幂等的。具体来说，如果两个委托相等，则它们必须产生相同的布局。要更改布局，请用另一个实例替换该委托，并使新实例的 [shouldRelayout] 在传入旧实例时返回 true。

重写 [getSize] 以控制布局的整体大小。布局的大小不能依赖于子组件的布局属性。这是一项简化委托实现的设计决策：这样一来，如果父级的大小依赖于子组件，委托实现就不必再处理各种固有尺寸函数。如果你想构建一个自定义布局，其大小根据子组件来确定，则需要创建一个自定义渲染对象。可参见配合 [ContainerRenderObjectMixin] 和 [RenderBoxContainerDefaultsMixin] 使用的 [MultiChildRenderObjectWidget] 作为入门，或参见 [RenderStack] 作为实现示例。

重写 [performLayout] 以确定子组件的大小和位置。[performLayout] 的实现必须对每个子组件恰好调用一次 [layoutChild]，但可以按任意顺序对子组件调用 [layoutChild]。通常，委托会使用从一个子组件的 [layoutChild] 返回的大小，来确定另一个子组件在 [performLayout] 中的约束，或确定该子组件或另一个子组件在 [positionChild] 中的偏移量。

重写 [shouldRelayout] 以确定委托发生变化时何时需要重新计算子组件的布局。

触发重新布局最高效的方式是为 [MultiChildLayoutDelegate] 的构造函数提供一个 `relayout` 参数。自定义布局会监听此值，每当该 Listenable 通知其监听器时（例如 [Animation] 每次 tick 时）就会重新布局。这使自定义布局得以避免流水线中的构建阶段。

每个子组件都必须包裹在一个 [LayoutId] 组件中，以指定用于向委托标识该子组件的 id。[LayoutId.id] 在 [CustomMultiChildLayout] 所管理的子组件中必须唯一。

{@tool snippet}

下面是 [performLayout] 的一个示例实现，它使一个组件（跟随者）与另一个组件（引导者）大小相同：

```dart
// Define your own slot numbers, depending upon the id assigned by LayoutId.
// Typical usage is to define an enum like the one below, and use those
// values as the ids.
enum _Slot {
  leader,
  follower,
}

class FollowTheLeader extends MultiChildLayoutDelegate {
  @override
  void performLayout(Size size) {
    Size leaderSize = Size.zero;

    if (hasChild(_Slot.leader)) {
      leaderSize = layoutChild(_Slot.leader, BoxConstraints.loose(size));
      positionChild(_Slot.leader, Offset.zero);
    }

    if (hasChild(_Slot.follower)) {
      layoutChild(_Slot.follower, BoxConstraints.tight(leaderSize));
      positionChild(_Slot.follower, Offset(size.width - leaderSize.width,
          size.height - leaderSize.height));
    }
  }

  @override
  bool shouldRelayout(MultiChildLayoutDelegate oldDelegate) => false;
}
```

{@end-tool}

该委托给予引导者组件宽松的约束，这意味着子组件自行决定要采用的大小（须适应给定的大小）。委托随后记住该子组件的大小，并将其置于左上角。

委托随后给予跟随者组件严格的约束，强制其与引导者组件的大小一致。委托随后将跟随者组件置于右下角。

无论对引导者组件和跟随者组件调用 [layoutChild] 的顺序如何，它们都会按其在子组件列表中出现的顺序进行绘制。

另请参阅：

- [CustomMultiChildLayout]，使用此委托的组件。
- [RenderCustomMultiChildLayoutBox]，使用此委托的渲染对象。

## 构造函数

### new

```dart
MultiChildLayoutDelegate({Listenable? relayout})
```

创建一个布局委托。

每当 [relayout] 通知其监听器时，布局就会更新。

## 实例方法

### getSize

```dart
Size getSize(BoxConstraints constraints)
```

重写此方法，根据传入的约束返回该对象的大小。

该大小不能反映子组件的大小。如果此布局具有固定的宽度或高度，返回的大小可以反映这一点；该大小将被限制在给定的约束范围内。

默认情况下，会尝试在给定约束下将盒子的大小调整为尽可能大。

### hasChild

```dart
bool hasChild(Object childId)
```

如果为指定的 id 提供了非 null 的 LayoutChild，则为 true。

如果子组件列表可能发生变化，可从 [performLayout] 方法中调用此方法，以确定有哪些子组件可用。

由于大小不允许依赖于子组件，因此不能从 [getSize] 中调用此方法。

### layoutChild

```dart
Size layoutChild(Object childId, BoxConstraints constraints)
```

要求子组件在 constraints 参数指定的限制内更新其布局。返回子组件的大小。

从你的 [performLayout] 函数中调用此方法来布局每个子组件。每次调用 [performLayout] 函数时，必须使用此函数对每个子组件恰好布局一次。

### performLayout

```dart
void performLayout(Size size)
```

重写此方法，根据此组件的大小对所有子组件进行布局和定位。

此方法必须为每个子组件调用 [layoutChild]，还应使用 [positionChild] 指定每个子组件的最终位置。

### positionChild

```dart
void positionChild(Object childId, Offset offset)
```

指定子组件的原点相对于此原点的位置。

从你的 [performLayout] 函数中调用此方法来定位每个子组件。如果没有为某个子组件调用此方法，其位置将保持不变。子组件的初始位置为 (0,0)，即 [RenderCustomMultiChildLayoutBox] 的左上角。

### shouldRelayout

```dart
bool shouldRelayout(covariant MultiChildLayoutDelegate oldDelegate)
```

重写此方法，在子组件需要重新布局时返回 true。

应比较当前委托与给定的 `oldDelegate` 的字段，如果字段的差异会导致布局不同，则返回 true。

### toString

```dart
String toString()
```

重写
重写此方法，在 [debugDumpRenderTree] 等函数打印的调试数据中包含额外信息。

默认返回该类的 [runtimeType]。
