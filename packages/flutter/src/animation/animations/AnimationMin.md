---
title: AnimationMin
slug: AnimationMin-class
---

追踪另外两个动画中较小值的动画。

此动画的 [value] 是 [first] 和 [next] 的值中的较小者。

## 构造函数

### new

```dart
AnimationMin(Animation<T> first, Animation<T> next)
```

创建一个 [AnimationMin]。

两个参数都可以是 [AnimationMin] 本身，以此组合多个动画。
