---
title: ViewFocusState
slug: ViewFocusState-enum
---

表示给定 [FlutterView] 的焦点状态。

当焦点丢失时，该 view 的焦点状态会变为 [ViewFocusState.unfocused]。

当获得焦点时，该 view 的焦点状态会变为 [ViewFocusState.focused]。

同一个 view 内合法的转换有：

- 从 [ViewFocusState.focused] 到 [ViewFocusState.unfocused]。
- 从 [ViewFocusState.unfocused] 到 [ViewFocusState.focused]。

另请参阅：

- [ViewFocusDirection]，指定焦点转移的方向。
- [ViewFocusEvent]，传达某个 [FlutterView] 焦点变化的信息。

## 枚举值

### unfocused

表示某个 view 不具有平台焦点。

### focused

表示某个 view 具有平台焦点。
