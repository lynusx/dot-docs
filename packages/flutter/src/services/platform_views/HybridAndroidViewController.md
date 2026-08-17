---
title: HybridAndroidViewController
slug: HybridAndroidViewController-class
---

控制一个使用 Android 视图层级（view hierarchy）合成的 Android 视图。此控制器由 [PlatformViewsService.initHybridAndroidView] 工厂方法创建。

## 静态方法

### checkIfSupported

```dart
Future<bool> checkIfSupported()
```

执行一次运行时检查，以确定当前设备是否支持 HCPP 模式。

