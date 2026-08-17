---
title: ReverseTween
slug: ReverseTween-class
---

一个 [Tween]，以相反方向对其 [parent] 求值。

## 构造函数

### new

```dart
ReverseTween(Tween<T> parent)
```

构造一个 [Tween]，以相反方向对其 [parent] 求值。

## 实例属性

### parent

此补间动画（Tween）的值与父对象反向求值后的值相同。

此补间动画的 [begin] 是父对象的 [end]，其 [end] 是父对象的 [begin]。[lerp] 方法返回 `parent.lerp(1.0 - t)`，其 [evaluate] 方法与此类似。
