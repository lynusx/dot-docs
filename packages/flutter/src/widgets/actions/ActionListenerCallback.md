---
title: ActionListenerCallback
slug: ActionListenerCallback-typedef
---

```dart
typedef ActionListenerCallback = void Function(Action<Intent> action)
```

[Action] 用来通知其状态变化的一类回调。

要注册一个动作监听器，请调用 [Action.addActionListener]。
