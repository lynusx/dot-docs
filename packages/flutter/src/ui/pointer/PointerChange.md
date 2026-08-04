---
title: PointerChange
slug: PointerChange-enum
---

How the pointer has changed since the last report.

## 枚举值

### cancel
The input from the pointer is no longer directed towards this receiver.

### add
The device has started tracking the pointer.

For example, the pointer might be hovering above the device, having not yet made contact with the surface of the device.

### remove
The device is no longer tracking the pointer.

For example, the pointer might have drifted out of the device's hover detection range or might have been disconnected from the system entirely.

### hover
The pointer has moved with respect to the device while not in contact with the device.

### down
The pointer has made contact with the device.

### move
The pointer has moved with respect to the device while in contact with the device.

### up
The pointer has stopped making contact with the device.

### panZoomStart
A pan/zoom has started on this pointer.

This type of event will always have kind [PointerDeviceKind.trackpad].

### panZoomUpdate
The pan/zoom on this pointer has updated.

This type of event will always have kind [PointerDeviceKind.trackpad].

### panZoomEnd
The pan/zoom on this pointer has ended.

This type of event will always have kind [PointerDeviceKind.trackpad].

