---
title: PlatformViewsRegistry
slug: PlatformViewsRegistry-class
---

一个负责为平台视图生成唯一标识符的注册表。

一个 Flutter 应用只有一个 [PlatformViewsRegistry]，可以通过 [platformViewsRegistry] 获取器访问它。

## 实例方法

### getNextPlatformViewId

```dart
int getNextPlatformViewId()
```

为平台视图分配一个唯一标识符。

平台视图标识符可以指向一个从未创建过的平台视图、一个已被销毁的平台视图，或一个处于存活状态的平台视图。

平台视图标识符通常会被传给平台视图组件，由该组件负责创建平台视图并管理其生命周期。

