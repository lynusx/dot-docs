---
title: RenderSliverGrid
slug: RenderSliverGrid-class
---

将多个盒子子级以二维排列方式放置的 sliver。

[RenderSliverGrid] 会将其子级放置在由 [gridDelegate] 决定的任意位置。每个子级都会被强制设为 [gridDelegate] 指定的尺寸。

另请参阅：

- [RenderSliverList]，将其子级排列成线性数组。
- [RenderSliverFixedExtentList]，将其子级排列成主轴方向具有固定范围的线性数组。

## 构造函数

### new

```dart
RenderSliverGrid({
  required RenderSliverBoxChildManager childManager,
  required SliverGridDelegate gridDelegate,
})
```

创建一个包含多个盒子子级、其尺寸和位置由委托决定的 sliver。

## 实例属性

### gridDelegate

no setter
控制子级尺寸和位置的委托。
