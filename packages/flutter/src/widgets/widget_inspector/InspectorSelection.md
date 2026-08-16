---
title: InspectorSelection
slug: InspectorSelection-class
---

检查器的可变选择状态。

## 构造函数

### new

```dart
InspectorSelection()
```

创建一个 [InspectorSelection] 实例。

## 实例属性

### active

无 setter
所选渲染对象是否仍附着在树上，还是已超出作用域。

### candidates

无 setter
作为候选被选中的渲染对象。

工具可能希望遍历候选列表。

### current

无 setter
通常来自 [candidates] 列表的所选渲染对象。

设置 [candidates] 或调用 [clear] 会重置该选择。

如果选择无效，则返回 null。

### currentElement

无 setter
与所选 [current] 的 [RenderObject] 相对应的所选 [Element]。

设置 [candidates] 或调用 [clear] 会重置该选择。

如果选择无效，则返回 null。

### index

无 setter
候选列表中当前被选中的项的索引。

## 实例方法

### clear

```dart
void clear()
```

将选择设置为空。

### clearCandidates

```dart
void clearCandidates()
```

清空 [candidates]，但不改变 [current] 或 [currentElement]。

用于从 DevTools 或其他工具更新选择时，避免在覆盖层上绘制过时的设备端命中测试候选项。
