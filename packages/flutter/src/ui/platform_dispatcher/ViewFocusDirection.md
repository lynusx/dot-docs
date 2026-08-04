---
title: ViewFocusDirection
slug: ViewFocusDirection-enum
---

Represents the direction in which the focus transitioned across [FlutterView]s.

See also:

- [ViewFocusState], that specifies the current focus state of a [FlutterView].
- [ViewFocusEvent], that conveys information about a [FlutterView] focus change.

## 枚举值

### undefined
Indicates the focus transition did not have a direction.

This is typically associated with focus being programmatically requested or when focus is lost.

### forward
Indicates the focus transition was performed in a forward direction.

This is typically result of the user pressing tab.

### backward
Indicates the focus transition was performed in a backward direction.

This is typically result of the user pressing shift + tab.

