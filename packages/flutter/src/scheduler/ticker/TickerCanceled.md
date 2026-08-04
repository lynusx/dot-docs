---
title: TickerCanceled
slug: TickerCanceled-class
---

Exception thrown by [Ticker] objects on the [TickerFuture.orCancel] future when the ticker is canceled.

## 构造函数

### new

```dart
const TickerCanceled([Ticker? ticker])
```

Creates a canceled-ticker exception.

## 实例属性

### ticker
Reference to the [Ticker] object that was canceled.

This may be null in the case that the [Future] created for [TickerFuture.orCancel] was created after the ticker was canceled.

