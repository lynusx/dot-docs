---
title: AnimationMax
slug: AnimationMax-class
---

追踪另外两个动画中较大值的动画。

此动画的 [value] 是 [first] 和 [next] 的值中的较大者。

## 构造函数

### new

```dart
AnimationMax(Animation<T> first, Animation<T> next)
```

创建一个 [AnimationMax]。

两个参数都可以是 [AnimationMax] 本身，以此组合多个动画。
