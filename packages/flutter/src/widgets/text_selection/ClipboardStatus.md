---
title: ClipboardStatus
slug: ClipboardStatus-enum
---

用户剪贴板上内容状态的枚举。

## 枚举值

### pasteable

剪贴板内容可以粘贴，例如长度非零的字符串。

### unknown

剪贴板的状态未知。由于获取剪贴板数据是异步的（见 [Clipboard.getData]），首次接收剪贴板内容之前通常会处于这个状态。

### notPasteable

剪贴板上的内容不可粘贴，例如剪贴板为空时。
