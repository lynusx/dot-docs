---
title: NextFocusAction
slug: NextFocusAction-class
---

An [Action] that moves the focus to the next focusable node in the focus order.

This action is the default action registered for the [NextFocusIntent], and by default is bound to the [LogicalKeyboardKey.tab] key in the [WidgetsApp].

See [FocusTraversalPolicy] for more information about focus traversal.

## 实例方法

### invoke

```dart
bool invoke(NextFocusIntent intent)
```

override
Attempts to pass the focus to the next widget.

Returns true if a widget was focused as a result of invoking this action.

Returns false when the traversal reached the end and the engine must pass focus to platform UI.

