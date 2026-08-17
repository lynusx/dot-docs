---
title: timeDilation
slug: timeDilation-function
---

### get

```dart
double timeDilation()
```

按此倍数放慢动画速度，以便于开发调试。

### set

```dart
timeDilation(double value)
```

如果 [SchedulerBinding] 已完成初始化，设置时间膨胀系数会自动调用 [SchedulerBinding.resetEpoch]，以确保调度器绑定的使用方看到的时间戳始终是递增的。

在绑定初始化之前设置此值是安全的。
