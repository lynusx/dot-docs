---
title: DisplayFeatureState
slug: DisplayFeatureState-enum
---

显示特征的状态，包含可折叠特征姿态的相关信息。

姿态是柔性屏幕各部分或物理屏幕面板所构成的形状，其设计灵感来自并类似于 [Android 的姿态（Postures）](https://developer.android.com/guide/topics/ui/foldables#postures)。

- 对于 [DisplayFeatureType.fold] 和 [DisplayFeatureType.hinge]，该状态即为姿态。
- 对于 [DisplayFeatureType.cutout]，此状态不会被使用，取值为 [DisplayFeatureState.unknown]。

## 枚举值

### unknown

该显示特征是一个 [DisplayFeatureType.cutout]，或该状态是新出现的、Flutter 尚未识别。

### postureFlat

可折叠设备完全展开。

呈现给用户的屏幕空间是平坦的。

### postureHalfOpened

折叠角度处于展开与闭合状态之间的中间位置。

柔性屏幕各部分之间、或物理屏幕面板之间存在一个非平坦的夹角，使得各屏幕开始彼此面对。
