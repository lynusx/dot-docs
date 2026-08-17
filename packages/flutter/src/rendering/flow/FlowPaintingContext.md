---
title: FlowPaintingContext
slug: FlowPaintingContext-class
---

[FlowDelegate] 用于绘制的上下文。

提供关于容器及子组件当前尺寸的信息，以及绘制子组件的机制。

另请参阅：

- [FlowDelegate]
- [Flow]
- [RenderFlow]

## 实例属性

### childCount

无设置器
可供绘制的子组件数量。

### size

无设置器
可绘制子组件的容器尺寸。

## 实例方法

### getChildSize

```dart
Size? getChildSize(int i)
```

第 [i] 个子组件的尺寸。

如果 [i] 为负数或超过 [childCount]，则返回 null。

### paintChild

```dart
void paintChild(int i, {Matrix4 transform, double opacity = 1.0})
```

使用给定的变换矩阵绘制第 [i] 个子组件。

该子组件会在一个坐标系中被绘制，此坐标系由容器的坐标系与给定变换矩阵组合而成。父组件坐标系的原点位于父组件的左上角，x 向右递增，y 向下递增。

容器会将子组件裁剪到自身边界内。
