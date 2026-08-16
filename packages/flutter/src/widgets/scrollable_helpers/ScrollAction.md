---
title: ScrollAction
slug: ScrollAction-class
---

一种 [Action]，会按传给它的 [ScrollIntent] 中配置的量来滚动相关的 [Scrollable]。

如果在给定 [BuildContext] 之上找不到可滚动组件，[PrimaryScrollController] 会被考虑用于 [ScrollAction] 的默认处理。

如果该可滚动组件的 [Scrollable.incrementCalculator] 为 null，当 [ScrollIntent.type] 设为 [ScrollIncrementType.page] 时默认值为滚动窗口大小的 80%，设为 [ScrollIncrementType.line] 时默认值为 50 个逻辑像素。

## 静态方法

### getDirectionalIncrement

```dart
double getDirectionalIncrement(
  ScrollableState state,
  ScrollIntent intent,
)
```

在考虑不同方向的情况下，计算出应移动的增量大小。
