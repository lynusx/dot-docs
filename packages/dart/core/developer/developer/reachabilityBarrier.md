---
title: reachabilityBarrier
slug: reachabilityBarrier-function
---

```dart
int reachabilityBarrier()
```

当前的可达性屏障状态。

可达性屏障状态提供了一种针对可达性进行同步的方式。在数值为 "x" 时，任何在 "value" < "x" 期间变为不可达的对象都已被回收，且与之关联的终结器都已被安排执行，也就是说，某个终结器尚未执行可靠地表明该对象在前一个屏障状态下仍然可达。

在当前屏障状态下变为不可达的对象，可能尚未被回收或终结。

注意：不保证一定会有前向进展。某个实现可能会为该屏障状态永远返回相同的值。
