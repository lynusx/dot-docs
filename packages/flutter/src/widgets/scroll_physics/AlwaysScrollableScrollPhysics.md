---
title: AlwaysScrollableScrollPhysics
slug: AlwaysScrollableScrollPhysics-class
---

始终允许用户滚动的滚动物理效果。

这会覆盖默认行为——默认情况下，当没有可滚动内容时会禁用滚动。它不会改变对越界滚动（overscroll）的处理方式。

在 Android 上，越界滚动默认会被限制（clamp），并产生越界滚动辉光效果。在 iOS 上，越界滚动会加载一个弹簧效果，在释放后将滚动视图弹回其正常范围。

另请参阅：

- [ScrollPhysics]，若需要默认行为，可用它代替本类。
- [BouncingScrollPhysics]，提供 iOS 上的回弹式越界滚动行为。
- [ClampingScrollPhysics]，提供 Android 上的限制式越界滚动行为。

## 构造函数

### new

```dart
const AlwaysScrollableScrollPhysics({ScrollPhysics? parent})
```

创建始终允许用户滚动的滚动物理效果。
