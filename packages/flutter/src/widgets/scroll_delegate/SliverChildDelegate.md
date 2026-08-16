---
title: SliverChildDelegate
slug: SliverChildDelegate-class
---

一个为 sliver 提供子组件的委托。

许多 sliver 会惰性构建其盒状子组件，以避免创建比 [Viewport] 中可见数量更多的子组件。它们不是接收显式的子组件 [List]，而是通过 [SliverChildDelegate] 接收子组件。

不常见的做法是继承 [SliverChildDelegate]；相反，通常应考虑使用已有的、为构建器回调或显式子组件列表提供适配的子类。

{@template flutter.widgets.SliverChildDelegate.lifecycle}

## 子元素的生命周期

### 创建

在列表布局过程中，可见子组件的 element、state 和 render object 会基于已有组件（例如 [SliverChildListDelegate] 的情形）或惰性提供的组件（例如 [SliverChildBuilderDelegate] 的情形）被惰性创建出来。

### 销毁

当某个子组件滚出可见区域时，与之关联的 element 子树、state 和 render object 都会被销毁。当同一位置的子组件再次滚回可见区域时，将惰性地重新创建一个新的子组件，连同新的 element、state 和 render object。

### 缓解销毁带来的影响

为了在子元素滚入和滚出可见区域时保留状态，可以采用以下几种做法：

- 将驱动非平凡 UI 状态的业务逻辑的所有权移出 sliver 子组件子树。例如，如果一个列表包含帖子，其点赞数来自某个已缓存的网络响应，那么应把帖子列表及其点赞数存储在列表之外的数据模型中。让 sliver 子组件 UI 子树能够很容易地根据这个作为唯一数据源（source-of-truth）的模型对象重新创建出来。子组件子树中只用 [StatefulWidget] 存储瞬时性的 UI 状态。

- 让 [KeepAlive] 作为需要被保留的 sliver 子组件子树的根组件。[KeepAlive] 组件会将子树最顶层的 render object 子节点标记为需要保持存活。当与之关联的最顶层 render object 滚出可见区域时，sliver 会将该子组件的 render object（以及由此关联的 element 和 state）保存在一个缓存列表中，而不是销毁它们。当再次滚回可见区域时，该 render object 会按原样重绘（前提是在此期间没有被标记为脏）。

这种做法只有在 [SliverChildDelegate] 的子类没有通过 `addAutomaticKeepAlives` 和 `addRepaintBoundaries` 用 [AutomaticKeepAlive]、[RepaintBoundary] 等其他组件包裹子组件子树时才有效。

- 使用 [AutomaticKeepAlive] 组件（[SliverChildListDelegate] 默认会插入该组件）。[AutomaticKeepAlive] 允许后代组件自行控制该子树是否真正保持存活，这与无条件保持子树存活的 [KeepAlive] 形成对比。

举例来说，[EditableText] 组件会在其文本框获得输入焦点时，通知其 sliver 子组件 element 子树保持存活。如果它没有焦点，且没有其他后代通过 [KeepAliveNotification] 发出保持存活的信号，那么该 sliver 子组件 element 子树在滚出可见区域时就会被销毁。

[AutomaticKeepAlive] 的后代组件通常通过使用 [AutomaticKeepAliveClientMixin]，实现 [AutomaticKeepAliveClientMixin.wantKeepAlive] getter 并调用 [AutomaticKeepAliveClientMixin.updateKeepAlive] 来发出保持存活的信号。

## 在同一个 [Viewport] 中使用多个委托

如果在同一个滚动视图中使用了多个委托，每个委托的第一个子组件将始终被布局，即使它超出了当前可见区域。这是因为整个滚动视图的 [estimateMaxScrollOffset] 至少需要一个子组件，因为它是根据当前已构建的子组件来估算剩余子组件范围的。
{@endtemplate}

另请参阅：

- [SliverChildBuilderDelegate]，使用构建器回调来构造子组件的委托。
- [SliverChildListDelegate]，持有显式子组件列表的委托。

## 构造函数

### new

```dart
const SliverChildDelegate()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

## 实例属性

### estimatedChildCount

无 setter
返回该委托将要构建的子组件数量的估计值。

当 [estimateMaxScrollOffset] 返回 null 时，用于估算最大滚动偏移量。

如果子组件数量没有上限，或者数量难以估计，则返回 null。

一旦 [build] 返回了 null，此方法必须随后返回一个精确的非 null 数值，因为该值被用于实现 [RenderSliverBoxChildManager.childCount]。

## 实例方法

### build

```dart
Widget? build(BuildContext context, int index)
```

返回具有给定索引的子组件。

如果被要求为超出已有数量的索引构建组件，应返回 null。如果返回了 null，此后 [estimatedChildCount] 必须返回一个精确的非 null 数值（该值随后用于实现 [RenderSliverBoxChildManager.childCount]）。

子类通常会重写此函数，并将其子组件包裹在 [AutomaticKeepAlive]、[IndexedSemantics] 和 [RepaintBoundary] 组件中。

此方法返回的值会被缓存。若要表明组件已发生变化，必须提供一个新的委托，且新委托的 [shouldRebuild] 方法必须返回 true。

### debugFillDescription

```dart
void debugFillDescription(List<String> description)
```

向给定的描述中添加额外信息，供 [toString] 使用。

### didFinishLayout

```dart
void didFinishLayout(int firstIndex, int lastIndex)
```

在布局结束时调用，表示布局现已完成。

`firstIndex` 参数是本次布局中包含的第一个子组件的索引，`lastIndex` 参数是本次布局中包含的最后一个子组件的索引。

对于希望跟踪底层渲染树中包含哪些子组件的子类很有用。

### estimateMaxScrollOffset

```dart
double? estimateMaxScrollOffset(
  int firstIndex,
  int lastIndex,
  double leadingScrollOffset,
  double trailingScrollOffset,
)
```

返回所有子组件的最大滚动范围的估计值。

如果子类掌握有关其最大滚动范围的额外信息，应重写此函数。

默认实现返回 null，这会使调用方根据给定的参数外推出最大滚动偏移量。

### findIndexByKey

```dart
int? findIndexByKey(Key key)
```

查找与给定 key 关联的子元素的索引。

此方法会在 [SliverMultiBoxAdaptorElement] 的 `performRebuild` 过程中被调用，以检查某个子组件是否已移动到不同的位置。它应返回与给定 key 关联的子元素的索引，如果未找到则返回 null。

如果未提供此方法，当子组件构建器返回子组件的顺序发生变化时，某个子组件可能无法映射到其已有的 [RenderObject]，这可能导致状态丢失。

### shouldRebuild

```dart
bool shouldRebuild(covariant SliverChildDelegate oldDelegate)
```

每当向该 sliver 提供了一个新的子组件委托实例时调用。

如果新实例所表示的信息与旧实例不同，该方法应返回 true，否则应返回 false。

如果该方法返回 false，[build] 调用可能会被优化掉。
