---
title: MaskFilter
slug: MaskFilter-class
---

在绘制形状时应用的遮罩滤镜。遮罩滤镜是一个函数，它接收一张彩色像素位图，返回另一张彩色像素位图。

此类的实例通过 [Paint] 对象上的 [Paint.maskFilter] 使用。

## 构造函数

### blur

```dart
const MaskFilter.blur(BlurStyle _style, double _sigma)
```

创建一个遮罩滤镜，将正在绘制的形状进行模糊处理。

这通常用于近似模拟阴影效果。

`style` 参数控制要绘制的效果种类，参阅 [BlurStyle]。

`sigma` 参数控制效果的大小，它是所应用高斯模糊的标准差，必须大于零。sigma 值大致对应效果半径（以像素为单位）的一半。

模糊是一个开销较大的操作，因此应谨慎使用。

参数不能为空。

另请参阅：

- [Canvas.drawShadow]，一种绘制阴影更高效的方式。
