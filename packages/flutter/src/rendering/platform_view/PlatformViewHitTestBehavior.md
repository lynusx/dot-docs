---
title: PlatformViewHitTestBehavior
slug: PlatformViewHitTestBehavior-enum
---

How an embedded platform view behave during hit tests.

## 枚举值

### opaque
Opaque targets can be hit by hit tests, causing them to both receive events within their bounds and prevent targets visually behind them from also receiving events.

### translucent
Translucent targets both receive events within their bounds and permit targets visually behind them to also receive events.

### transparent
Transparent targets don't receive events within their bounds and permit targets visually behind them to receive events.

