---
title: SystemTextScaler
slug: SystemTextScaler-class
---

一种 [TextScaler]，反映用户在平台无障碍设置中对字体缩放的偏好。

## 实例属性

### textScaleFactor

override
表示用户当前对字体缩放比例偏好的数值。

这个数值通常用于比较不同的 [SystemTextScaler] 实例。两个 [textScaleFactor] 相同的 [SystemTextScaler] 实例会被视为相等，因为它们的 [scale] 方法在给定相同输入字体大小时会产生相同的输出。但是，[textScaleFactor] 不应用于算术运算。
