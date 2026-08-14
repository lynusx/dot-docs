---
title: SynchronousFuture
slug: SynchronousFuture-class
---

一种 [Future]，其 [then] 实现会立即调用回调。

这与 [Future.value] 类似，区别在于该值在同一次事件循环迭代中即可获取。

⚠ 此类适用于以下场景：需要暴露单一 API，通常希望所有内容同步执行，但在极少数情况下又需要切换到异步模型。**一般应避免使用此类，因为这种双模式行为非常难以调试。**

[SynchronousFuture] 永远不会以错误状态完成。

## 构造函数

### new

```dart
SynchronousFuture(T _value)
```

创建一个同步 Future。

另请参阅：

- [Future.value]，了解如何创建一个以某个值完成的常规 [Future]。
