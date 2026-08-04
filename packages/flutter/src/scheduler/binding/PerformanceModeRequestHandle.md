---
title: PerformanceModeRequestHandle
slug: PerformanceModeRequestHandle-class
---

An opaque handle that keeps a request for [DartPerformanceMode] active until disposed.

To create a [PerformanceModeRequestHandle], use [SchedulerBinding.requestPerformanceMode]. The component that makes the request is responsible for disposing the handle.

## 实例方法

### dispose

```dart
void dispose()
```

Call this method to signal to [SchedulerBinding] that a request for a [DartPerformanceMode] is no longer needed.

This method must only be called once per object.

