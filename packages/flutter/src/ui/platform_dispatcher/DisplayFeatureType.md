---
title: DisplayFeatureType
slug: DisplayFeatureType-enum
---

[DisplayFeature] 的类型，描述该 [DisplayFeature] 的行为以及是否会遮挡显示。

某些类型的 [DisplayFeature]（如 [DisplayFeatureType.fold]）可以在不实际妨碍屏幕绘制的情况下被报告，它们有助于了解屏幕在哪里弯折或存在折痕。在这种情况下，[DisplayFeature.bounds] 的宽度可以为 0。

[DisplayFeatureType.fold] 和 [DisplayFeatureType.hinge] 类型的屏幕所形成的形状称为姿态，在 [DisplayFeature.state] 中体现。例如，[DisplayFeatureState.postureFlat] 姿态表示各屏幕构成一个平面。

![带铰链显示特征的设备](https://flutter.github.io/assets-for-api-docs/assets/hardware/display_feature_hinge.png)

![带折痕显示特征的设备](https://flutter.github.io/assets-for-api-docs/assets/hardware/display_feature_fold.png)

![带开孔显示特征的设备](https://flutter.github.io/assets-for-api-docs/assets/hardware/display_feature_cutout.png)

## 枚举值

### unknown

[DisplayFeature] 的类型是新出现的，Flutter 尚未识别。

### fold

柔性屏幕上的一处折痕，不存在物理间隙。

此显示特征类型的边界表示屏幕产生折痕的位置。

### hinge

一处带铰链的物理分隔，使两块显示面板可以折叠。

### cutout

屏幕上一处不显示内容的区域，通常用于容纳摄像头或传感器。
