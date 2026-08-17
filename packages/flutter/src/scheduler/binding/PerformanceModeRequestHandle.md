---
title: PerformanceModeRequestHandle
slug: PerformanceModeRequestHandle-class
---

一个不透明句柄，用于让对 [DartPerformanceMode] 的请求保持有效，直到被释放为止。

创建 [PerformanceModeRequestHandle] 需使用 [SchedulerBinding.requestPerformanceMode]。发起请求的组件负责释放该句柄。

## 实例方法

### dispose

```dart
void dispose()
```

调用此方法向 [SchedulerBinding] 表明不再需要对 [DartPerformanceMode] 的请求。

每个对象只能调用此方法一次。
