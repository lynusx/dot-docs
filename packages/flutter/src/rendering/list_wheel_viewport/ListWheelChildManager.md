---
title: ListWheelChildManager
slug: ListWheelChildManager-class
---

[RenderListWheelViewport] 用于管理其子组件的委托（delegate）。

在布局期间，[RenderListWheelViewport] 会要求此委托创建在视口中可见的子组件，并移除不再可见的子组件。

## 实例属性

### childCount

无设置器
可提供给 [RenderListWheelViewport] 的子组件的最大数量。

如果非 null，子组件的索引范围将为 `[0, childCount - 1]`。

如果为 null，则子组件的范围没有显式限制，但索引必须是连续的。如果对某个索引调用 [childExistsAt] 返回 false，则表示该索引已超出范围上限。

## 实例方法

### childExistsAt

```dart
bool childExistsAt(int index)
```

检查此委托能否为给定索引提供一个子组件。

此函数与给定索引处的子组件是否已附加到 [RenderListWheelViewport] 无关。

### createChild

```dart
void createChild(int index, {required RenderBox? after})
```

在给定索引处创建一个新的子组件，并将其更新到 [RenderListWheelViewport] 的子组件列表中。如果没有子组件对应 `index`，则不执行任何操作。

允许使用负数索引创建子组件。

### removeChild

```dart
void removeChild(RenderBox child)
```

移除与给定 RenderBox 对应的子组件元素。
