---
title: FloatingHeaderSnapConfiguration
slug: FloatingHeaderSnapConfiguration-class
---

指定浮动页眉如何"吸附"（即以动画方式）进入或离开视图。

另请参阅：

- [RenderSliverFloatingPersistentHeader.maybeStartSnapAnimation] 和 [RenderSliverFloatingPersistentHeader.maybeStopSnapAnimation]，用于开始或停止浮动页眉的动画。
- [SliverAppBar]，用于创建可通过相应参数实现固定、浮动及吸附进入视图的页眉。

## 构造函数

### new

```dart
FloatingHeaderSnapConfiguration({
  Curve curve = Curves.ease,
  Duration duration = const Duration(milliseconds: 300),
})
```

创建一个对象，用于指定浮动页眉如何"吸附"（即以动画方式）进入或离开视图。

## 实例属性

### curve

吸附动画曲线。

### duration

吸附动画的持续时长。
