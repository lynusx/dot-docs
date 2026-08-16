---
title: ScrollActivityDelegate
slug: ScrollActivityDelegate-class
---

[ScrollActivity] 的后端。

[ScrollActivity] 的子类用它来操纵所作用的滚动视图。

另请参阅：

- [ScrollActivity]：使用本类作为其委托对象。
- [ScrollPositionWithSingleContext]：本接口的主要实现。

## 实例属性

### axisDirection

无 setter
该滚动视图的滚动方向。

## 实例方法

### applyUserOffset

```dart
void applyUserOffset(double delta)
```

按给定数值更新滚动位置。

适用于用户直接操纵滚动位置的场景，例如拖动滚动视图。通常会应用 [ScrollPhysics.applyPhysicsToUserOffset] 以及其他适合用户驱动滚动的变换。

### goBallistic

```dart
void goBallistic(double velocity)
```

终止当前活动，并以给定速度启动一个弹道活动。

### goIdle

```dart
void goIdle()
```

终止当前活动，并启动一个空闲活动。

### setPixels

```dart
double setPixels(double pixels)
```

将滚动位置更新为给定的像素值。

返回 overscroll 值（如果有的话）。更多信息参见 [ScrollPosition.setPixels]。
