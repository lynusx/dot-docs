---
title: RenderSliverMultiBoxAdaptor
slug: RenderSliverMultiBoxAdaptor-class
---

拥有多个盒状子组件的 sliver。

[RenderSliverMultiBoxAdaptor] 是拥有多个盒状子组件的 sliver 的基类。这些子组件由 [RenderSliverBoxChildManager] 管理，后者让子类可以在布局期间惰性创建子组件。子类通常只会创建填满 [SliverConstraints.remainingPaintExtent] 实际所需的那些子组件。

对该渲染对象添加和移除子组件的约定，比普通渲染对象更严格：

- 子组件可以被移除，除非它在本次布局过程中已经完成了布局。
- 子组件只能在 [childManager] 的调用期间被添加，且仅当没有对应该索引的子组件时才能添加（或者对应该索引的子组件已先被移除）。

另请参阅：

- [RenderSliverToBoxAdapter]，只有单个盒状子组件。
- [RenderSliverList]，将其子组件排列成线性数组。
- [RenderSliverFixedExtentList]，将其子组件排列成主轴方向上具有固定范围的线性数组。
- [RenderSliverGrid]，将其子组件排列在任意位置。

## 构造函数

### new

```dart
RenderSliverMultiBoxAdaptor({
  required RenderSliverBoxChildManager childManager,
})
```

创建一个拥有多个盒状子组件的 sliver。

## 实例属性

### childManager

无 setter
管理此对象子组件的委托对象。

[RenderSliverMultiBoxAdaptor] 并不持有一份具体的子组件列表，而是使用 [RenderSliverBoxChildManager] 在布局期间创建子组件，以填满 [SliverConstraints.remainingPaintExtent]。

### debugChildIntegrityEnabled

无 setter
表示是否启用了完整性检查。

将此属性设置为 true 会立即执行一次完整性检查。

完整性检查包括：

1. 验证 childList 中子组件的索引是升序排列的。2. 验证不存在因 [move] 而产生的悬空 keepalive 子组件。

## 实例方法

### addInitialChild

```dart
bool addInitialChild({int index = 0, double layoutOffset = 0.0})
```

在布局期间调用，创建并添加具有给定索引和滚动偏移的子组件。

如有必要，会调用 [RenderSliverBoxChildManager.createChild] 来实际创建并添加子组件；子组件也可能是从缓存中获取的，参见 [SliverMultiBoxAdaptorParentData.keepAlive]。

如果没有缓存的子组件、且 `createChild` 也没有添加任何子组件，则返回 false；否则返回 true。

不会对新的子组件进行布局。

调用此方法时不存在任何可见的子组件，因此在调用 `createChild` 期间不能移除任何子组件。同样，除了 `createChild` 创建并返回的那个子组件外，也不应在该调用期间添加任何其他子组件。

### calculateLeadingGarbage

```dart
int calculateLeadingGarbage({required int firstIndex})
```

返回 `firstIndex` 之前需要被垃圾回收的子组件数量。

另请参阅：

- [collectGarbage]，接收需要被垃圾回收的前导和后置子组件数量。
- [calculateTrailingGarbage]，类似地返回需要被垃圾回收的后置子组件数量。

### calculateTrailingGarbage

```dart
int calculateTrailingGarbage({required int lastIndex})
```

返回 `lastIndex` 之后需要被垃圾回收的子组件数量。

另请参阅：

- [collectGarbage]，接收需要被垃圾回收的前导和后置子组件数量。
- [calculateLeadingGarbage]，类似地返回需要被垃圾回收的前导子组件数量。

### collectGarbage

```dart
void collectGarbage(int leadingGarbage, int trailingGarbage)
```

在布局之后调用，传入子组件列表首尾两端可被垃圾回收的子组件数量。

[SliverMultiBoxAdaptorParentData.keepAlive] 属性被设置为 true 的子组件会被移入缓存，而不是直接丢弃。

此方法还会回收此前被保持存活、但现在已不再需要的子组件。因此，每次运行 [performLayout] 时都应调用它，即使两个参数均为零也不例外。

另请参阅：

- [calculateLeadingGarbage]，可用于确定此处的 `leadingGarbage`。
- [calculateTrailingGarbage]，可用于确定此处的 `trailingGarbage`。

### debugAssertChildListIsNonEmptyAndContiguous

```dart
bool debugAssertChildListIsNonEmptyAndContiguous()
```

断言已具象化的子组件列表非空，且索引序列是连续的。

始终返回 true。

### indexOf

```dart
int indexOf(RenderBox child)
```

返回给定子组件的索引，该索引取自子组件 [parentData] 中的 [SliverMultiBoxAdaptorParentData.index] 字段。

### insertAndLayoutChild

```dart
RenderBox? insertAndLayoutChild(
  BoxConstraints childConstraints, {
  required RenderBox? after,
  bool parentUsesSize = false,
})
```

在布局期间调用，在给定子组件之后创建、添加并布局新的子组件。

如有必要，会调用 [RenderSliverBoxChildManager.createChild] 来实际创建并添加子组件；子组件也可能是从缓存中获取的，参见 [SliverMultiBoxAdaptorParentData.keepAlive]。

返回新的子组件。配置该子组件滚动偏移的责任由调用方承担。

在此过程中，`after` 子组件之后的子组件可能会被移除。只能添加这一个新的子组件。

### insertAndLayoutLeadingChild

```dart
RenderBox? insertAndLayoutLeadingChild(
  BoxConstraints childConstraints, {
  bool parentUsesSize = false,
})
```

在布局期间调用，在 [firstChild] 之前创建、添加并布局新的子组件。

如有必要，会调用 [RenderSliverBoxChildManager.createChild] 来实际创建并添加子组件；子组件也可能是从缓存中获取的，参见 [SliverMultiBoxAdaptorParentData.keepAlive]。

返回新的子组件；如果没有获取到子组件，则返回 null。

如果此前的第一个子组件及其后续子组件尚未在本次布局过程中完成布局，此调用可能会将它们移除。除了 `createChild` 创建并返回的那个子组件外，不应在该调用期间添加任何其他子组件。

### paintExtentOf

```dart
double paintExtentOf(RenderBox child)
```

返回给定子组件在主轴方向上的尺寸，取自该子组件的 [RenderBox.size] 属性。此值仅在布局完成后才有效。
