---
title: OverScrollHeaderStretchConfiguration
slug: OverScrollHeaderStretchConfiguration-class
---

指定拉伸页眉如何触发 [AsyncCallback]。

另请参阅：

- [SliverAppBar]，用于创建可拉伸进入过度滚动区域并触发回调函数的页眉。

## 构造函数

### new

```dart
OverScrollHeaderStretchConfiguration({
  double stretchTriggerOffset = 100.0,
  AsyncCallback? onStretchTrigger,
})
```

创建一个对象，用于指定拉伸页眉如何激活 [AsyncCallback]。

## 实例属性

### onStretchTrigger

当用户过度滚动到 [stretchTriggerOffset] 指定的偏移量时执行的回调函数。

### stretchTriggerOffset

触发 [onStretchTrigger] 所需的过度滚动偏移量。
