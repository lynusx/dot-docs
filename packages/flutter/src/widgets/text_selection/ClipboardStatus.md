---
title: ClipboardStatus
slug: ClipboardStatus-enum
---

An enumeration of the status of the content on the user's clipboard.

## 枚举值

### pasteable
The clipboard content can be pasted, such as a String of nonzero length.

### unknown
The status of the clipboard is unknown. Since getting clipboard data is asynchronous (see [Clipboard.getData]), this status often exists while waiting to receive the clipboard contents for the first time.

### notPasteable
The content on the clipboard is not pasteable, such as when it is empty.

