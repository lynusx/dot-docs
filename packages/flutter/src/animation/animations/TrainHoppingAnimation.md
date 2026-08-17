---
title: TrainHoppingAnimation
slug: TrainHoppingAnimation-class
---

此动画一开始代理第一个动画，但当该动画的值与第二个动画的值交叉时（原因可能是第二个动画正朝相反方向运行，也可能是其中一个动画超过了另一个），该动画会跳跃到代理第二个动画。

当 [TrainHoppingAnimation] 从代理第一个动画切换为代理第二个动画时，会调用 [onSwitchedTrain] 回调。

如果两个动画的初始值相同，则 [TrainHoppingAnimation] 会立即跳跃到第二个动画，且不会调用 [onSwitchedTrain] 回调。如果只提供了一个动画（即第二个动画为 null），则 [TrainHoppingAnimation] 只会代理第一个动画。

由于即使此对象自身没有任何监听器，它也必须持续追踪这两个动画，因此它不会在所有监听器被移除时自动关闭，而是公开了一个 [dispose()] 方法。调用此方法即可关闭该对象。

## 构造函数

### new

```dart
TrainHoppingAnimation(
  Animation<double>? _currentTrain,
  Animation<double>? _nextTrain, {
  VoidCallback? onSwitchedTrain,
})
```

创建一个跳跃动画（train-hopping animation）。

当前动画（current train）参数不能为 null，但下一个动画（next train）参数可以为 null。如果下一个动画为 null，则此对象只会代理第一个动画，且永不跳跃。

## 实例属性

### currentTrain

无设置器
当前驱动此动画的动画。

当调用 [onSwitchedTrain] 时，此对象所指代的实际动画会从第一个动画变为第二个动画。

### onSwitchedTrain

当此动画切换为由第二个动画驱动时调用。

如果传给构造函数的两个动画在调用构造函数时的值相同，则不会调用此回调。在这种情况下，会从一开始就使用第二个动画，而忽略第一个动画。

## 实例方法

### dispose

```dart
void dispose()
```

重写
释放此动画使用的所有资源。调用此方法后，该对象将不再可用。
