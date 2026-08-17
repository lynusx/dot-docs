---
title: PointMode
slug: PointMode-enum
---

定义在绘制一组点时，点的列表应如何解读。

由 [Canvas.drawPoints] 和 [Canvas.drawRawPoints] 使用。

## 枚举值

### points

将每个点分别绘制。

如果 [Paint.strokeCap] 为 [StrokeCap.round]，每个点会绘制为一个直径等于 [Paint.strokeWidth] 的圆，按 [Paint] 描述的方式填充（忽略 [Paint.style]）。

否则，每个点会绘制为一个边长为 [Paint.strokeWidth] 的坐标轴对齐正方形，按 [Paint] 描述的方式填充（忽略 [Paint.style]）。

### lines

将每两个点组成的序列绘制为一条线段。

如果点的数量为奇数，最后一个点会被忽略。

线条按 [Paint] 描述的方式描边（忽略 [Paint.style]）。

### polygon

将整个点序列绘制为一条连续的线。

线条按 [Paint] 描述的方式描边（忽略 [Paint.style]）。
