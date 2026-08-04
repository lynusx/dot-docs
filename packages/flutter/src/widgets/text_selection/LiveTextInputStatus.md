---
title: LiveTextInputStatus
slug: LiveTextInputStatus-enum
---

An enumeration that indicates whether the current device is available for Live Text input.

See also:
- [LiveText], where the availability of Live Text input can be obtained.

## 枚举值

### enabled
This device supports Live Text input currently.

### unknown
The status of the Live Text input is unknown. Since getting the Live Text input availability is asynchronous (see [LiveText.isLiveTextInputAvailable]), this status often exists while waiting to receive the status value for the first time.

### disabled
The current device doesn't support Live Text input.

