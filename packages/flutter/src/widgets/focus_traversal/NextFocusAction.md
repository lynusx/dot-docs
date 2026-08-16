---
title: NextFocusAction
slug: NextFocusAction-class
---

一个 [Action]，将焦点移动到焦点顺序中的下一个可聚焦节点。

该 action 是为 [NextFocusIntent] 注册的默认 action，在 [WidgetsApp] 中默认绑定到 [LogicalKeyboardKey.tab] 键。

关于焦点遍历的更多信息，参见 [FocusTraversalPolicy]。

## 实例方法

### invoke

```dart
bool invoke(NextFocusIntent intent)
```

override
尝试将焦点传递给下一个组件。

如果调用该 action 后成功使某个组件获得焦点，则返回 true。

当遍历到达末尾、引擎必须将焦点交还给平台 UI 时，返回 false。
