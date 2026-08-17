---
title: RenderProxyBoxWithHitTestBehavior
slug: RenderProxyBoxWithHitTestBehavior-class
---

一个 RenderProxyBox 子类，允许自定义命中测试行为。

## 构造函数

### new

```dart
RenderProxyBoxWithHitTestBehavior({
  HitTestBehavior behavior = HitTestBehavior.deferToChild,
  RenderBox? child,
})
```

为子类初始化成员变量。

默认情况下，[behavior] 为 [HitTestBehavior.deferToChild]。

## 实例属性

### behavior

在决定命中测试如何向子组件传播、以及是否考虑其后方的目标时，应表现出的命中测试行为。

默认值为 [HitTestBehavior.deferToChild]。

可选值及其含义参见 [HitTestBehavior]。
