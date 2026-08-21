---
title: SliderInteraction
slug: SliderInteraction-enum
---

用户与 [Slider] 交互的可能方式。

## 枚举值

### tapAndSlide

允许用户通过点按或滑动轨道上的任意位置与 [Slider] 交互。

基本上允许所有可能的交互方式。

这与 [SliderInteraction.slideOnly] 不同：当你尝试在滑块之外的位置滑动时，滑块会移动到首次接触的位置。

### tapOnly

仅允许用户通过点按轨道上的任意位置与 [Slider] 交互。

滑动交互会被忽略。

### slideOnly

仅允许用户通过滑动轨道上的任意位置与 [Slider] 交互。

点按交互会被忽略。

### slideThumb

仅允许用户通过滑动滑块与 [Slider] 交互。

轨道上的点按和滑动交互都会被忽略。
