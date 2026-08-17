---
title: TickerCanceled
slug: TickerCanceled-class
---

ticker 被取消时，[Ticker] 对象在 [TickerFuture.orCancel] future 上抛出的异常。

## 构造函数

### new

```dart
const TickerCanceled([Ticker? ticker])
```

创建一个 ticker 已取消异常。

## 实例属性

### ticker

指向被取消的 [Ticker] 对象的引用。

如果为 [TickerFuture.orCancel] 创建的 [Future] 是在 ticker 被取消之后才创建的，此值可能为 null。
