---
title: debugAssertAllSchedulerVarsUnset
slug: debugAssertAllSchedulerVarsUnset-function
---

```dart
bool debugAssertAllSchedulerVarsUnset(String reason)
```

Returns true if none of the scheduler library debug variables have been changed.

This function is used by the test framework to ensure that debug variables haven't been inadvertently changed.

See [the scheduler library](scheduler/scheduler-library.html) for a complete list.

