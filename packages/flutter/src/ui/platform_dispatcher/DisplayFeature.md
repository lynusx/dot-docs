---
title: DisplayFeature
slug: DisplayFeature-class
---

屏幕上可能被某个硬件特征遮挡的区域。

此值仅在 Android 上会被填充。

[bounds] 以逻辑像素度量。在双屏设备上，坐标系以左侧或顶部屏幕左上角为 (0,0)，并扩展至涵盖两块屏幕以及它们之间的可视空间。

[type] 描述了该行为，以及 [DisplayFeature] 是否会遮挡显示。例如，[DisplayFeatureType.hinge] 和 [DisplayFeatureType.cutout] 都会遮挡显示，而 [DisplayFeatureType.fold] 不会。

![带铰链显示特征的设备](https://flutter.github.io/assets-for-api-docs/assets/hardware/display_feature_hinge.png)

![带折痕显示特征的设备](https://flutter.github.io/assets-for-api-docs/assets/hardware/display_feature_fold.png)

![带开孔显示特征的设备](https://flutter.github.io/assets-for-api-docs/assets/hardware/display_feature_cutout.png)

[state] 包含可折叠特征（[DisplayFeatureType.hinge] 和 [DisplayFeatureType.fold]）姿态的相关信息。姿态是屏幕的形状，例如 [DisplayFeatureState.postureFlat] 或 [DisplayFeatureState.postureHalfOpened]。对于 [DisplayFeatureType.cutout]，此状态不会被使用，取值为 [DisplayFeatureState.unknown]。

## 实例属性

### bounds

此显示特征在 flutter view 中占据的区域，以逻辑像素度量。

在双屏设备上，Flutter view 从左侧或顶部屏幕的左上角延伸到右侧或底部屏幕的右下角，包括任何显示特征所占据的可视区域。显示特征的边界就是在此坐标系中报告的。

例如，在竖屏模式下的双屏设备上：

- [Rect.left] 给出左侧屏幕的大小，以逻辑像素表示。
- [Rect.right] 给出左侧屏幕大小加铰链宽度之和。

### state

显示特征的姿态，仅对折痕和铰链会被填充。

对于开孔，此值为 [DisplayFeatureState.unknown]。

### type

显示特征的类型，例如铰链、折痕、开孔。
