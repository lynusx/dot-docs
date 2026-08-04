---
title: defaultSchedulingStrategy
slug: defaultSchedulingStrategy-function
---

```dart
bool defaultSchedulingStrategy({
  required int priority,
  required SchedulerBinding scheduler,
})
```

The default [SchedulingStrategy] for [SchedulerBinding.schedulingStrategy].

If there are any frame callbacks registered, only runs tasks with a [Priority] of [Priority.animation] or higher. Otherwise, runs all tasks.

