---
title: LiveTextInputStatus
slug: LiveTextInputStatus-enum
---

表示当前设备是否可用于 Live Text 输入的枚举。

另请参阅：

- [LiveText]，可从中获取 Live Text 输入的可用性。

## 枚举值

### enabled

当前设备支持 Live Text 输入。

### unknown

Live Text 输入的状态未知。由于获取 Live Text 输入可用性是异步的（见 [LiveText.isLiveTextInputAvailable]），首次接收状态值之前通常会处于这个状态。

### disabled

当前设备不支持 Live Text 输入。
