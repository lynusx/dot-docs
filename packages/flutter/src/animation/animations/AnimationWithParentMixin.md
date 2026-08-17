---
title: AnimationWithParentMixin
slug: AnimationWithParentMixin-mixin
---

通过将行为委托给给定的 [parent] Animation，实现 [Animation] 接口的大部分功能。

要实现一个由父动画驱动的 [Animation]，只需混入此类，实现 [parent]，并实现 `T get value` 即可。

如需定义从 0 到 1 范围内的值的映射，请考虑改为继承 [Tween]。

## 实例属性

### parent

无设置器
此动画将代理其值的动画。

在此对象的生命周期内，该动画必须保持不变。如果希望在不同时刻代理不同的动画，请考虑使用 [ProxyAnimation]。

### status

无设置器
此动画的当前状态。

## 实例方法

### addListener

```dart
void addListener(VoidCallback listener)
```

每当动画的值发生变化时调用该监听器。

可以使用 [removeListener] 移除监听器。

### addStatusListener

```dart
void addStatusListener(AnimationStatusListener listener)
```

每当动画的状态发生变化时调用该监听器。

可以使用 [removeStatusListener] 移除监听器。

### removeListener

```dart
void removeListener(VoidCallback listener)
```

停止在动画的值发生变化时调用该监听器。

可以使用 [addListener] 添加监听器。

### removeStatusListener

```dart
void removeStatusListener(AnimationStatusListener listener)
```

停止在动画的状态发生变化时调用该监听器。

可以使用 [addStatusListener] 添加监听器。
