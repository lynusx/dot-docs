---
title: PreviousFocusAction
slug: PreviousFocusAction-class
---

An [Action] that moves the focus to the previous focusable node in the focus order.

This action is the default action registered for the [PreviousFocusIntent], and by default is bound to a combination of the [LogicalKeyboardKey.tab] key and the [LogicalKeyboardKey.shift] key in the [WidgetsApp].

See [FocusTraversalPolicy] for more information about focus traversal.

## 实例方法

### invoke

```dart
bool invoke(PreviousFocusIntent intent)
```

override
Attempts to pass the focus to the previous widget.

Returns true if a widget was focused as a result of invoking this action.

Returns false when the traversal reached the beginning and the engine must pass focus to platform UI.

