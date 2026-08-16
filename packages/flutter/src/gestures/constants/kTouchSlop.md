---
title: kTouchSlop
slug: kTouchSlop-variable
---

触摸需要移动的距离，框架据此判定该手势为滚动手势；反过来说，也是触摸可移动的最大距离，超过该距离框架就能确定该手势不是点击。

若总位移量小于或等于 [kTouchSlop]，则不视为拖拽；若位移量大于 [kTouchSlop]，则视为拖拽。
