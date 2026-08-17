---
title: DeviceOrientation
slug: DeviceOrientation-enum
---

指定某个特定的设备方向。

要确定各个取值分别对应哪种方向，首先将设备摆放为其默认方向（即系统显示开机图标时最初使用的方向，或硬件 logo 或标记朝上的方向，或摄像头朝上的方向）。如果这是竖屏方向，那么它就是 [portraitUp]；否则就是 [landscapeLeft]。围绕贯穿屏幕的轴，将设备逆时针旋转 90 度时，你就会依次经过此枚举中按给定顺序排列的每一个取值。

对于默认方向为横屏的设备，将设备从默认方向顺时针旋转 90 度得到的方向是 [portraitUp]。

由 [SystemChrome.setPreferredOrientations] 使用。

## 枚举值

### portraitUp

如果设备以竖屏方式显示开机图标，那么开机图标显示的方向就是 [portraitUp]。否则，设备以横屏方式显示开机图标，此方向是将设备从开机方向顺时针旋转 90 度得到的。

### landscapeLeft

从 [portraitUp] 逆时针旋转 90 度得到的方向。

如果设备以横屏方式显示开机图标，那么开机图标显示的方向就是 [landscapeLeft]。

### portraitDown

与 [portraitUp] 相差 180 度的方向。

### landscapeRight

从 [portraitUp] 顺时针旋转 90 度得到的方向。
