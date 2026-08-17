---
title: CompoundAnimation
slug: CompoundAnimation-class
---

一个用于组合多个动画的接口。子类只需实现 `value` 获取器来控制子动画的组合方式。可以链式调用以组合两个以上的动画。

例如，要创建一个是另外两个动画之和的动画，可以继承此类并定义 `T get value = first.value + second.value;`。

默认情况下，[CompoundAnimation] 的 [status] 在 [next] 动画正在运行时为其状态，否则为 [first] 动画的状态。

## 构造函数

### new

```dart
CompoundAnimation({required Animation<T> first, required Animation<T> next})
```

创建一个 [CompoundAnimation]。

两个参数都可以是 [CompoundAnimation] 本身，以此组合多个动画。

## 实例属性

### first

第一个子动画。当两者都未处于动画状态时，以它的状态为准。

### next

第二个子动画。

### status

重写
无设置器
根据 [first] 和 [next] 的状态获取此动画的状态。

默认行为是：如果 [next] 动画正在运行，则使用它的状态；否则默认使用 [first] 的状态。
