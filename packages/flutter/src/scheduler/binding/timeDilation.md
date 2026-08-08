---
title: timeDilation
slug: timeDilation-function
---

### get

```dart
double timeDilation()
```

Slows down animations by this factor to help in development.

### set

```dart
timeDilation(double value)
```

If the [SchedulerBinding] has been initialized, setting the time dilation automatically calls [SchedulerBinding.resetEpoch] to ensure that time stamps seen by consumers of the scheduler binding are always increasing.

It is safe to set this before initializing the binding.
