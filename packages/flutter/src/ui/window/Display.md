---
title: Display
slug: Display-class
---

[FlutterView] 渲染所在的一个可配置显示器。

使用 [FlutterView.display] 获取该 view 所在的当前显示器。

## 实例属性

### devicePixelRatio

此显示器的设备像素比。

对于附加到此显示器的所有 view 对象，此值与 [FlutterView.devicePixelRatio] 的值相同。

### id

此显示器的唯一标识符。

此标识符在 Flutter 框架已知的显示器列表中是唯一的，并非源自任何特定平台的显示器标识符。

### refreshRate

此显示器的刷新率，单位为 FPS。

### size

此显示器的物理尺寸。
