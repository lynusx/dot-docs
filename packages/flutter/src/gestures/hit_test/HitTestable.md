---
title: HitTestable
slug: HitTestable-class
---

一个可以对指针进行命中测试的对象。

## 实例方法

### hitTest

```dart
void hitTest(HitTestResult result, Offset position)
```

已弃用。请改用 [hitTestInView]。

### hitTestInView

```dart
void hitTestInView(
  HitTestResult result,
  Offset position,
  int viewId,
)
```

将在 `viewId` 所标识的视图中、给定 `position` 处命中的对象所对应的 [HitTestEntry] 填充到提供的 [HitTestResult] 中。
