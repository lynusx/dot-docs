---
title: TickerCallback
slug: TickerCallback-typedef
---

```dart
typedef TickerCallback = void Function(Duration elapsed)
```

传给 [Ticker] 类构造函数的回调的函数签名。

参数为从 Ticker 上次启动时的帧时间戳到当前帧时间戳之间经过的时间。
