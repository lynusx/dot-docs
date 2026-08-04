---
title: StatusTransitionWidget
slug: StatusTransitionWidget-class
---

A widget that rebuilds when the given animation changes status.

## 构造函数

### new

```dart
const StatusTransitionWidget({
  Key? key,
  required Animation<double> animation,
})
```

Initializes fields for subclasses.

## 实例属性

### animation
The animation to which this widget is listening.

## 实例方法

### build

```dart
Widget build(BuildContext context)
```

Override this method to build widgets that depend on the current status of the animation.

