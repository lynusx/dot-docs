---
title: SelectionChangedCause
slug: SelectionChangedCause-enum
---

指示是什么触发了所选文本的变化（包括光标位置的变化）。

## 枚举值

### tap

用户点击了文本，导致选区（或光标位置）发生变化。

### doubleTap

用户快速连续点击了文本两次，导致选区（或光标位置）发生变化。

### longPress

用户长按了文本，导致选区（或光标位置）发生变化。

### forcePress

用户对文本进行了强按（force press），导致选区（或光标位置）发生变化。

### keyboard

用户使用键盘改变了选区或光标位置。

键盘触发的选区变化可能由输入法编辑器（IME）引起，也可能由无障碍工具（例如 Android 上的 TalkBack）引起。

### toolbar

用户使用选择工具栏改变了选区或光标位置。

例如，用户点击工具栏中的"全选"选项。

### drag

用户通过在一段文本上拖动鼠标改变了选区。

### stylusHandwriting

用户使用手写笔（stylus）手写改变了选区。

目前，此功能仅在 iPadOS 14+ 上通过 Scribble 功能支持，或在 Android API 34+ 上通过 Scribe 功能支持。
