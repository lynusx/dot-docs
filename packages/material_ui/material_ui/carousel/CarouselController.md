---
title: CarouselController
slug: CarouselController-class
---

[CarouselView] 的控制器。

使用轮播控制器有助于显示轮播列表中第一个可见的项目。

## 构造函数

### new

```dart
CarouselController({int initialItem = 0})
```

创建一个轮播控制器。

## 实例属性

### initialItem

首次创建 [CarouselView] 时展开到最大尺寸的项目。

### leadingItem

无设置器
[CarouselView] 中当前首个项目的索引。

{@macro material_ui.CarouselView.onIndexChanged}

## 实例方法

### animateToItem

```dart
Future<void> animateToItem(
  int index, {
  Duration duration = const Duration(milliseconds: 300),
  Curve curve = Curves.ease,
})
```

将被控制的轮播动画滚动到指定的项目索引。

对于 [CarouselView]，此方法会滚动轮播，使 [index] 处的项目成为首个项目。

如果 [index] 小于 0，轮播会滚动到第一个项目。如果 [index] 大于项目数量，轮播会滚动到最后一个项目。

对于 [CarouselView.weighted]，此方法会通过动画使 [index] 处的项目占据由 `flexWeights` 中最大权重决定的主要、最突出的位置。

该动画使用提供的 [Duration] 和 [Curve]。动画完成后，返回的 [Future] 会完成。

[Duration] 默认为 300 毫秒，[Curve] 默认为 [Curves.ease]。

当 [CarouselView.infinite] 为 true 时，即使目标项目在反方向上更近，动画也总是向前滚动以到达目标项目。

如果轮播未与此控制器关联，则此方法不执行任何操作。
