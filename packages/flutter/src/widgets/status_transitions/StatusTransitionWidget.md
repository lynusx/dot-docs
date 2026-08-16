---
title: StatusTransitionWidget
slug: StatusTransitionWidget-class
---

一个会在给定动画状态发生变化时重建的组件。

## 构造函数

### new

```dart
const StatusTransitionWidget({
  Key? key,
  required Animation<double> animation,
})
```

为子类初始化字段。

## 实例属性

### animation

该组件所监听的动画。

## 实例方法

### build

```dart
Widget build(BuildContext context)
```

重写此方法以构建依赖于该动画当前状态的组件。
