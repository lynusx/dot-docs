---
title: AnimationMin
slug: AnimationMin-class
---

An animation that tracks the minimum of two other animations.

The [value] of this animation is the minimum of the values of [first] and [next].

## 构造函数

### new

```dart
AnimationMin(Animation<T> first, Animation<T> next)
```

Creates an [AnimationMin].

Either argument can be an [AnimationMin] itself to combine multiple animations.

