---
title: PointerChange
slug: PointerChange-enum
---

自上次报告以来该指针的变化情况。

## 枚举值

### cancel

来自该指针的输入不再指向此接收方。

### add

设备已开始跟踪该指针。

例如，该指针可能正悬停在设备上方，尚未接触设备表面。

### remove

设备不再跟踪该指针。

例如，该指针可能已漂移出设备的悬停检测范围，或已完全与系统断开连接。

### hover

该指针相对于设备发生了移动，但未与设备接触。

### down

该指针已与设备接触。

### move

该指针在与设备接触的状态下，相对于设备发生了移动。

### up

该指针已停止与设备接触。

### panZoomStart

此指针上的一次平移/缩放已经开始。

此类型的事件总是具有 [PointerDeviceKind.trackpad] 种类。

### panZoomUpdate

此指针上的平移/缩放已更新。

此类型的事件总是具有 [PointerDeviceKind.trackpad] 种类。

### panZoomEnd

此指针上的平移/缩放已经结束。

此类型的事件总是具有 [PointerDeviceKind.trackpad] 种类。
