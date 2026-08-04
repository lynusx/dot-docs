---
title: ViewFocusState
slug: ViewFocusState-enum
---

Represents the focus state of a given [FlutterView].

When focus is lost, the view's focus state changes to [ViewFocusState.unfocused].

When focus is gained, the view's focus state changes to [ViewFocusState.focused].

Valid transitions within a view are:

- [ViewFocusState.focused] to [ViewFocusState.unfocused].
- [ViewFocusState.unfocused] to [ViewFocusState.focused].

See also:

- [ViewFocusDirection], that specifies the focus direction.
- [ViewFocusEvent], that conveys information about a [FlutterView] focus change.

## 枚举值

### unfocused
Specifies that a view does not have platform focus.

### focused
Specifies that a view has platform focus.

