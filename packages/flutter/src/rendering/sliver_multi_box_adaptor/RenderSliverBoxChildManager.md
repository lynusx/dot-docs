---
title: RenderSliverBoxChildManager
slug: RenderSliverBoxChildManager-class
---

[RenderSliverMultiBoxAdaptor] 用于管理其子组件的委托对象。

[RenderSliverMultiBoxAdaptor] 对象会惰性地具象化其子组件，以避免在视口外不可见的子组件上耗费资源。该委托让这些对象能够创建和移除子组件，并估算整个子组件列表所占的总滚动偏移范围。

## 实例属性

### childCount

无 setter
调用以获取子组件总数的精确度量值。

必须返回比 `createChild` 实际能够创建子组件的最大 `index` 大 1 的数值。

当 [createChild] 无法为某个正的 `index` 添加子组件时，会使用该值来确定 sliver 的精确尺寸。它必须返回一个准确、精确的非空值。如果 [createChild] 始终都能创建子组件（例如对于无限列表），则不会调用该属性。

### estimatedChildCount

无 setter
对 [childCount] 的最佳可用估计值；如果没有可用的估计值，则为 null。

它与 [childCount] 的区别在于：[childCount] 永远不会返回 null（并且在子组件数量尚不可知时，即 [createChild] 方法尚未收到一个不创建子组件的 index 时，不得访问它）。

另请参阅：

- [SliverChildDelegate.estimatedChildCount]，该 getter 会将取值委托给它。

## 实例方法

### createChild

```dart
void createChild(int index, {required RenderBox? after})
```

在布局期间需要新的子组件时调用。该子组件应被插入到子组件列表中的合适位置，即 `after` 子组件之后（若 `after` 为 null，则插入到列表开头）。其 index 和滚动偏移会被自动设置为合适的值。

`index` 参数给出要显示的子组件的索引。该索引也可能被请求为负数。例如：如果用户从子组件 0 滚动到子组件 10，随后这些子组件变得小得多，接着用户又向上滚回去，此方法最终会被要求生成索引为 -1 的子组件。

如果没有子组件对应 `index`，则什么都不做。

索引零具体指代哪个子组件，取决于 [RenderSliverMultiBoxAdaptor] 的 `constraints` 中指定的 [GrowthDirection]。例如，如果子组件是字母表，那么当 [SliverConstraints.growthDirection] 为 [GrowthDirection.forward] 时，索引零是 A，索引 25 是 Z；反之，当 [SliverConstraints.growthDirection] 为 [GrowthDirection.reverse] 时，索引零是 Z，索引 25 是 A。

在调用 [createChild] 期间，如果其他子组件不是在本帧创建、且尚未在本帧内更新，则可以将其从 [RenderSliverMultiBoxAdaptor] 对象中移除。但不允许向此渲染对象添加任何其他子组件。

### debugAssertChildListLocked

```dart
bool debugAssertChildListLocked()
```

在调试模式下，断言此管理器当前并未期望对 [RenderSliverMultiBoxAdaptor] 的子组件列表进行任何修改。

此函数始终返回 true。

管理器不需要跟踪自己是否期望对 [RenderSliverMultiBoxAdaptor] 的子组件列表进行修改，可以在不做任何断言的情况下直接返回 true。

### didAdoptChild

```dart
void didAdoptChild(RenderBox child)
```

在 [RenderSliverMultiBoxAdaptor.adoptChild] 或 [RenderSliverMultiBoxAdaptor.move] 期间调用。

子类必须确保此函数返回后，子组件的 [RenderObject.parentData] 中的 [SliverMultiBoxAdaptorParentData.index] 字段准确反映了该子组件在子组件列表中的索引。

### didFinishLayout

```dart
void didFinishLayout()
```

在布局结束时调用，表示布局现已完成。

### didStartLayout

```dart
void didStartLayout()
```

在布局开始时调用，表示布局即将进行。

### estimateMaxScrollOffset

```dart
double estimateMaxScrollOffset(
  SliverConstraints constraints, {
  int? firstIndex,
  int? lastIndex,
  double? leadingScrollOffset,
  double? trailingScrollOffset,
})
```

调用以估算此对象的总可滚动范围。

必须返回从索引最小的子组件起点到索引最大的子组件终点之间的总距离。

### removeChild

```dart
void removeChild(RenderBox child)
```

从子组件列表中移除给定的子组件。

由 [RenderSliverMultiBoxAdaptor.collectGarbage] 调用，而后者本身由 [RenderSliverMultiBoxAdaptor] 的 `performLayout` 调用。

给定子组件的索引可以通过 [RenderSliverMultiBoxAdaptor.indexOf] 方法获取，该方法从子组件的 [RenderObject.parentData] 中的 [SliverMultiBoxAdaptorParentData.index] 字段读取索引值。

### setDidUnderflow

```dart
void setDidUnderflow(bool value)
```

在布局期间调用，表示此对象提供的子组件是否不足以让 [RenderSliverMultiBoxAdaptor] 填满 [SliverConstraints.remainingPaintExtent]。

通常在布局开始时无条件地以 false 调用，随后当 [RenderSliverMultiBoxAdaptor] 无法创建填满 [SliverConstraints.remainingPaintExtent] 所需的子组件时，再以 true 调用。

这对子类判断新添加的子组件是否会影响 [RenderSliverMultiBoxAdaptor] 的可见内容很有用。
