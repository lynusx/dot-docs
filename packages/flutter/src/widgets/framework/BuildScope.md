---
title: BuildScope
slug: BuildScope-class
---

用于确定 [BuildOwner.buildScope] 操作作用范围的类。

[BuildOwner.buildScope] 方法会重建所有与其 `context` 参数拥有相同 [Element.buildScope] 的脏（dirty）[Element]，并跳过那些拥有不同 [Element.buildScope] 的元素。

[Element] 默认与其父级拥有相同的 `buildScope`。特殊的 [Element] 可以重写 [Element.buildScope]，为其子孙元素创建一个独立的构建作用域。例如，[LayoutBuilder] 组件就建立了自己的 [BuildScope]，以确保在传入的约束条件确定之前，子孙 [Element] 不会过早地重建。

## 构造函数

### new

```dart
BuildScope({VoidCallback? scheduleRebuild})
```

创建一个 [BuildScope]，可选带上 [scheduleRebuild] 回调。

## 实例属性

### scheduleRebuild

一个可选的 [VoidCallback]，当此 [BuildScope] 中的 [Element] 首次被标记为脏（dirty）时会被调用。

这个回调通常意味着，必须在本帧的稍后阶段调用 [BuildOwner.buildScope] 方法，以重建此 [BuildScope] 中的脏元素。如果此作用域正在被 [BuildOwner.buildScope] 主动构建，则**不会**调用该回调，因为当 [BuildOwner.buildScope] 返回时，此 [BuildScope] 会处于干净状态。
