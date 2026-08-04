---
title: TabBarScrollController
slug: TabBarScrollController-class
---

The [ScrollController] for a [TabBar] widget.

## 实例方法

### debugCheckHasTabBarState

```dart
bool debugCheckHasTabBarState()
```

Asserts that this controller is currently attached to a [TabBar]'s [State].

To invoke this function, wrap it in an assert: `assert(debugCheckHasTabBarState());`

Does nothing if asserts are disabled. Always returns true.

