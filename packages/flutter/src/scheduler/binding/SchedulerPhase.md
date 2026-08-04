---
title: SchedulerPhase
slug: SchedulerPhase-enum
---

The various phases that a [SchedulerBinding] goes through during [SchedulerBinding.handleBeginFrame].

This is exposed by [SchedulerBinding.schedulerPhase].

The values of this enum are ordered in the same order as the phases occur, so their relative index values can be compared to each other.

See also:

- [WidgetsBinding.drawFrame], which pumps the build and rendering pipeline to generate a frame.

## 枚举值

### idle
No frame is being processed. Tasks (scheduled by [SchedulerBinding.scheduleTask]), microtasks (scheduled by [scheduleMicrotask]), [Timer] callbacks, event handlers (e.g. from user input), and other callbacks (e.g. from [Future]s, [Stream]s, and the like) may be executing.

### transientCallbacks
The transient callbacks (scheduled by [SchedulerBinding.scheduleFrameCallback]) are currently executing.

Typically, these callbacks handle updating objects to new animation states.

See [SchedulerBinding.handleBeginFrame].

### midFrameMicrotasks
Microtasks scheduled during the processing of transient callbacks are current executing.

This may include, for instance, callbacks from futures resolved during the [transientCallbacks] phase.

### persistentCallbacks
The persistent callbacks (scheduled by [SchedulerBinding.addPersistentFrameCallback]) are currently executing.

Typically, this is the build/layout/paint pipeline. See [WidgetsBinding.drawFrame] and [SchedulerBinding.handleDrawFrame].

### postFrameCallbacks
The post-frame callbacks (scheduled by [SchedulerBinding.addPostFrameCallback]) are currently executing.

Typically, these callbacks handle cleanup and scheduling of work for the next frame.

See [SchedulerBinding.handleDrawFrame].

