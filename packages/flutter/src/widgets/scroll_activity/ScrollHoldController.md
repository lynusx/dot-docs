---
title: ScrollHoldController
slug: ScrollHoldController-class
---

用于保持 [Scrollable] 静止的接口。

实现该接口的对象由 [ScrollPosition.hold] 返回。它会让可滚动组件保持静止，直到有新的活动开始或调用了 [cancel] 方法。

## 实例方法

### cancel

```dart
void cancel()
```

释放该 [Scrollable]，如有必要，可能会让其进入惯性滚动（ballistic）状态。
