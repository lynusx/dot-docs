---
title: RefreshIndicatorStatus
slug: RefreshIndicatorStatus-enum
---

Indicates current status of Material `RefreshIndicator`.

## 枚举值

### drag

Pointer is down.

### armed

Dragged far enough that an up event will run the onRefresh callback.

### snap

Animating to the indicator's final "displacement".

### refresh

Running the refresh callback.

### done

Animating the indicator's fade-out after refreshing.

### canceled

Animating the indicator's fade-out after not arming.
