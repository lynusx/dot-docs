---
title: RenderProxyBoxWithHitTestBehavior
slug: RenderProxyBoxWithHitTestBehavior-class
---

A RenderProxyBox subclass that allows you to customize the hit-testing behavior.

## 构造函数

### new

```dart
RenderProxyBoxWithHitTestBehavior({
  HitTestBehavior behavior = HitTestBehavior.deferToChild,
  RenderBox? child,
})
```

Initializes member variables for subclasses.

By default, the [behavior] is [HitTestBehavior.deferToChild].

## 实例属性

### behavior
How to behave during hit testing when deciding how the hit test propagates to children and whether to consider targets behind this one.

Defaults to [HitTestBehavior.deferToChild].

See [HitTestBehavior] for the allowed values and their meanings.

