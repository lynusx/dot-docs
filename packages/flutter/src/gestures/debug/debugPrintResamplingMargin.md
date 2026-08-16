---
title: debugPrintResamplingMargin
slug: debugPrintResamplingMargin-variable
---

是否将重采样余量（resampling margin）打印到控制台。

设置此项后，在调试模式下，每当 [GestureBinding] 触发一次重采样，重采样余量就会被输出到控制台。重采样余量指的是最后一次接收到的触摸事件的时间与当前采样时间之间的差值。正值表示重采样有效，此时可以考虑减小重采样偏移量以改善延迟；负值表示重采样失效，此时需要增大重采样偏移量，才能实现平滑的触摸事件处理。

在发布构建中，此设置不产生任何效果。
