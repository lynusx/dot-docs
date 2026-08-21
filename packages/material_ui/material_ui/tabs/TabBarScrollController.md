---
title: TabBarScrollController
slug: TabBarScrollController-class
---

[TabBar] 组件所使用的 [ScrollController]。

## 实例方法

### debugCheckHasTabBarState

```dart
bool debugCheckHasTabBarState()
```

断言此控制器当前已附加到某个 [TabBar] 的 [State] 上。

要调用此函数，请将其包裹在断言中：`assert(debugCheckHasTabBarState());`

如果断言被禁用，此函数不执行任何操作，且始终返回 true。
