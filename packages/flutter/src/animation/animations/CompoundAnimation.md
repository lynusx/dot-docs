---
title: CompoundAnimation
slug: CompoundAnimation-class
---

An interface for combining multiple Animations. Subclasses need only implement the `value` getter to control how the child animations are combined. Can be chained to combine more than 2 animations.

For example, to create an animation that is the sum of two others, subclass this class and define `T get value = first.value + second.value;`

By default, the [status] of a [CompoundAnimation] is the status of the [next] animation if [next] is moving, and the status of the [first] animation otherwise.

## 构造函数

### new

```dart
CompoundAnimation({required Animation<T> first, required Animation<T> next})
```

Creates a [CompoundAnimation].

Either argument can be a [CompoundAnimation] itself to combine multiple animations.

## 实例属性

### first
The first sub-animation. Its status takes precedence if neither are animating.

### next
The second sub-animation.

### status
override
no setter
Gets the status of this animation based on the [first] and [next] status.

The default is that if the [next] animation is moving, use its status. Otherwise, default to [first].

