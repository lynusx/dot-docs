---
title: ShowValueIndicator
slug: ShowValueIndicator-enum
---

描述 [Slider] 上的数值指示器在何种条件下显示。用于 [Slider.showValueIndicator] 和 [SliderThemeData.showValueIndicator]。

另请参阅：

- [Slider]，一个 Material Design 滑块组件。
- [SliderThemeData]，用于描述滑块主题的实际配置。

## 枚举值

### onlyForDiscrete

仅在拖动离散型滑块（即 [Slider.divisions] 非空的滑块）时显示数值指示器。

### onlyForContinuous

仅在拖动连续型滑块（即 [Slider.divisions] 为空的滑块）时显示数值指示器。

### always

拖动时显示数值指示器。

### onDrag

拖动时显示数值指示器。

### alwaysVisible

只要滑块具有 [Slider.onChanged] 回调，就始终显示数值指示器。

### never

永不显示数值指示器。
