---
title: RefreshIndicatorMode
slug: RefreshIndicatorMode-enum
---

The current state of the refresh control.

Passed into the [RefreshControlIndicatorBuilder] builder function so users can show different UI in different modes.

## 枚举值

### inactive

Initial state, when not being overscrolled into, or after the overscroll is canceled or after done and the sliver retracted away.

### drag

While being overscrolled but not far enough yet to trigger the refresh.

### armed

Dragged far enough that the onRefresh callback will run and the dragged displacement is not yet at the final refresh resting state.

### refresh

While the onRefresh task is running.

### done

While the indicator is animating away after refreshing.
