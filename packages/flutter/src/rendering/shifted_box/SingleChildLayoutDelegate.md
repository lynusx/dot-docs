---
title: SingleChildLayoutDelegate
slug: SingleChildLayoutDelegate-class
---

用于计算具有单个子组件的渲染对象的布局的委托对象（delegate）。

由 [CustomSingleChildLayout]（widgets 库中）和 [RenderCustomSingleChildLayoutBox]（rendering 库中）使用。

在被要求进行布局时，[CustomSingleChildLayout] 首先会使用传入的约束调用 [getSize] 来确定自身尺寸，然后调用 [getConstraintsForChild] 来确定要施加给子组件的约束。子组件完成布局后，[RenderCustomSingleChildLayoutBox] 会调用 [getPositionForChild] 来确定子组件的位置。

当提供了该类的新实例时，会调用 [shouldRelayout] 方法，以检查新实例所表示的信息是否确实发生了变化。

触发重新布局最高效的方式是在 [SingleChildLayoutDelegate] 的构造函数中提供一个 `relayout` 参数。自定义布局会监听此值，并在该 Listenable 通知其监听器时（例如 [Animation] 每次触发时）重新布局。这样自定义布局就可以避开管线中的构建阶段。

另请参阅：

- [CustomSingleChildLayout]，使用此委托对象的组件。
- [RenderCustomSingleChildLayoutBox]，使用此委托对象的渲染对象。

## 构造函数

### new

```dart
const SingleChildLayoutDelegate({Listenable? relayout})
```

创建一个布局委托对象。

每当 [relayout] 通知其监听器时，布局都会更新。

## 实例方法

### getConstraintsForChild

```dart
BoxConstraints getConstraintsForChild(BoxConstraints constraints)
```

给定传入约束后，子组件应使用的约束。

在布局期间，子组件会获得此函数返回的布局约束。子组件必须为自身选择一个满足这些约束的尺寸。

默认值为给定的约束。

### getPositionForChild

```dart
Offset getPositionForChild(Size size, Size childSize)
```

子组件应放置的位置。

`size` 参数是父级的尺寸，如果该尺寸不满足传给 [getSize] 的约束，那么它可能与 [getSize] 返回的值不同。`childSize` 参数是子组件的尺寸，该尺寸将满足 [getConstraintsForChild] 返回的约束。

默认值是将子组件定位在父级的左上角。

### getSize

```dart
Size getSize(BoxConstraints constraints)
```

给定传入约束后，此对象的尺寸。

默认值为满足给定约束的最大尺寸。

### shouldRelayout

```dart
bool shouldRelayout(covariant SingleChildLayoutDelegate oldDelegate)
```

每当向 [RenderCustomSingleChildLayoutBox] 对象提供自定义布局委托类的新实例时，或者每当使用自定义布局委托类的新实例创建新的 [CustomSingleChildLayout] 对象时（这两者其实是同一件事，因为后者是基于前者实现的），都会调用此方法。

如果新实例所表示的信息与旧实例不同，则此方法应返回 true，否则应返回 false。

如果此方法返回 false，那么对 [getSize]、[getConstraintsForChild] 和 [getPositionForChild] 的调用可能会被优化掉。

即使 [shouldRelayout] 返回 false，布局方法仍有可能被调用（例如，如果祖先节点改变了其布局）。布局方法也有可能在完全不调用 [shouldRelayout] 的情况下被调用（例如，如果父级改变了尺寸）。
