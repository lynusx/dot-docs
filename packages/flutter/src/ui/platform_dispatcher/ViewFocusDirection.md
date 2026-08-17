---
title: ViewFocusDirection
slug: ViewFocusDirection-enum
---

表示焦点在各个 [FlutterView] 之间转移的方向。

另请参阅：

- [ViewFocusState]，指定某个 [FlutterView] 的当前焦点状态。
- [ViewFocusEvent]，传达某个 [FlutterView] 焦点变化的信息。

## 枚举值

### undefined

表示此次焦点转移没有方向性。

这通常与以编程方式请求焦点，或焦点丢失的情况相关。

### forward

表示此次焦点转移是沿正向进行的。

这通常是用户按下 Tab 键的结果。

### backward

表示此次焦点转移是沿反向进行的。

这通常是用户按下 Shift + Tab 键的结果。
