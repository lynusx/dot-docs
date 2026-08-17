---
title: Clip
slug: Clip-enum
---

裁剪内容的几种不同方式。

另请参阅：

- [Paint.isAntiAlias]，通用绘制操作的抗锯齿开关。

## 枚举值

### none

完全不裁剪。

这是大多数组件的默认选项：如果内容没有超出组件边界，就不必为裁剪付出任何性能开销。

如果内容确实溢出，可以考虑以下 [Clip] 选项：

- [hardEdge]，裁剪速度最快，但精度较低。
- [antiAlias]，比 [hardEdge] 稍慢，但边缘经过平滑处理。
- [antiAliasWithSaveLayer]，比 [antiAlias] 慢得多，应尽量少用。

### hardEdge

进行裁剪，但不做抗锯齿处理。

此模式启用裁剪，但由于不做任何抗锯齿处理，曲线和非坐标轴对齐的直线边缘会呈现锯齿状。

比其他裁剪模式更快，但比 [none] 慢。

如果容器是坐标轴对齐的矩形，或圆角半径极小的坐标轴对齐圆角矩形，且需要裁剪，这是一个合理的选择。

另请参阅：

- [antiAlias]，当需要裁剪且形状不是坐标轴对齐矩形时推荐使用。

### antiAlias

带抗锯齿的裁剪。

此模式的裁剪边缘经过抗锯齿处理，当裁剪形状本身带有斜边、曲线或其他非坐标轴对齐的边缘时，能减少锯齿感。

比 [antiAliasWithSaveLayer] 快得多，但比 [hardEdge] 慢。

与 [hardEdge] 和 [antiAliasWithSaveLayer] 不同，这种裁剪可能出现边缘渗色的瑕疵（参见这个 [Skia Fiddle 示例](https://fiddle.skia.org/c/21cb4c2b2515996b537f36e7819288ae)）。

另请参阅：

- [hardEdge]，速度更快，但精度较低。
- [antiAliasWithSaveLayer]，速度慢得多，但可避免边缘渗色瑕疵。
- [Paint.isAntiAlias]，通用绘制操作的抗锯齿开关。

### antiAliasWithSaveLayer

带抗锯齿的裁剪，并在裁剪后立即执行 `saveLayer`。

此模式不仅会做抗锯齿裁剪，还会分配一个离屏缓冲区。后续所有绘制操作都会先在该缓冲区上进行，最后再裁剪并合成回来。

此模式非常慢。与 [antiAlias] 不同，它不会出现边缘渗色瑕疵，但由于引入了离屏缓冲区，语义会发生变化。例如可参见这个[不使用 `saveLayer` 的 Skia Fiddle](https://fiddle.skia.org/c/83ed46ceadaf90f36a4df3b98cbe1c35) 以及这个[使用 `saveLayer` 的 Skia Fiddle](https://fiddle.skia.org/c/704acfa049a7e99fbe685232c45d1582)。

仅在必要时使用此模式，例如当图像叠加在与之差异很大的背景色之上时。此时可以考虑是否能避免在同一位置叠加多种颜色（例如让背景色只出现在图像缺失的位置）。如果可行，应优先使用 [antiAlias]，因为它快得多。

另请参阅：

- [antiAlias]，速度快得多，裁剪效果相近。
- [Canvas.saveLayer]。
