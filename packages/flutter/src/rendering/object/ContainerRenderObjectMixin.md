---
title: ContainerRenderObjectMixin
slug: ContainerRenderObjectMixin-mixin
---

用于带有子组件列表的渲染对象的通用 mixin。

为具有子组件双向链表的渲染对象子类提供子组件模型。

[ChildType] 指定了子组件的类型（继承自 [RenderObject]），例如 [RenderBox]。

[ParentDataType] 在其子渲染对象上存储父容器数据。它必须继承 [ContainerParentDataMixin]，后者提供了遍历子组件的接口。此数据由使用此 mixin 的类实现的 [RenderObject.setupParentData] 填充。

当使用 [RenderBox] 作为子组件类型时，通常需要用到 [RenderBoxContainerDefaultsMixin]，并让父数据继承 [ContainerBoxParentData]。

此外，对于要返回给 [MultiChildRenderObjectWidget] 的渲染对象，此 mixin 是必需的。

另请参阅：

- [SlottedContainerRenderObjectMixin]，它将子组件组织到不同的命名插槽中。

## 实例属性

### childCount

no setter
子组件的数量。

### firstChild

no setter
子列表中的第一个子组件。

### lastChild

no setter
子列表中的最后一个子组件。

## 实例方法

### add

```dart
void add(ChildType child)
```

将子组件追加到此渲染对象子列表的末尾。

### addAll

```dart
void addAll(List<ChildType>? children)
```

将所有子组件添加到此渲染对象子列表的末尾。

### childAfter

```dart
ChildType? childAfter(ChildType child)
```

子列表中给定子组件之后的下一个子组件。

### childBefore

```dart
ChildType? childBefore(ChildType child)
```

子列表中给定子组件之前的上一个子组件。

### debugValidateChild

```dart
bool debugValidateChild(RenderObject child)
```

检查给定的渲染对象是否具有正确的 [runtimeType]，从而可以作为此渲染对象的子组件。

如果断言被禁用，则不执行任何操作。

始终返回 true。

### insert

```dart
void insert(ChildType child, {ChildType? after})
```

将子组件插入此渲染对象的子列表中，位于给定子组件之后。

如果 `after` 为 null，则将子组件插入列表开头，该子组件将成为新的 [firstChild]。

### move

```dart
void move(ChildType child, {ChildType? after})
```

将子列表中给定的 `child` 移动到另一个子组件之后。

比先移除再重新添加子组件更高效。要求该子组件已存在于子列表的某个位置。将 `after` 传入 null 可将子组件移动到子列表的开头。

### remove

```dart
void remove(ChildType child)
```

从子列表中移除此子组件。

要求该子组件必须已存在于子列表中。

### removeAll

```dart
void removeAll()
```

从此渲染对象的子列表中移除所有子组件。

比逐个移除更高效。
