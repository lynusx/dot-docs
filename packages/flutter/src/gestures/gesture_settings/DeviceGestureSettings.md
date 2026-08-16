---
title: DeviceGestureSettings
slug: DeviceGestureSettings-class
---

设备特定的手势设置，已换算为逻辑像素。

此配置可从 window 获取，但更常见的做法是从 [MediaQuery] 组件获取。

另请参阅：

- [ui.GestureSettings]，此配置的派生来源。

## 构造函数

### new

```dart
const DeviceGestureSettings({double? touchSlop})
```

创建一个新的 [DeviceGestureSettings]，其配置以逻辑像素表示。

### fromView

```dart
DeviceGestureSettings.fromView(ui.FlutterView view)
```

根据给定的 [view] 创建一个新的 [DeviceGestureSettings]。

## 实例属性

### panSlop

无设置器
平移手势的触摸容差值，以逻辑像素表示；如果未设置，则为 `null`。

### touchSlop

触摸容差值，以逻辑像素表示；如果未设置，则为 `null`。
