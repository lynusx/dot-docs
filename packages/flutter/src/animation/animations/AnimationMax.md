---
title: AnimationMax
slug: AnimationMax-class
---

An animation that tracks the maximum of two other animations.

The [value] of this animation is the maximum of the values of [first] and [next].

## 构造函数

### new

```dart
AnimationMax(Animation<T> first, Animation<T> next)
```

Creates an [AnimationMax].

Either argument can be an [AnimationMax] itself to combine multiple animations.

