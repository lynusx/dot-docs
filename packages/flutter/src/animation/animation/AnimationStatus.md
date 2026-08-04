---
title: AnimationStatus
slug: AnimationStatus-enum
---

The status of an animation.

## 枚举值

### dismissed
The animation is stopped at the beginning.

### forward
The animation is running from beginning to end.

### reverse
The animation is running backwards, from end to beginning.

### completed
The animation is stopped at the end.

## 实例属性

### isAnimating
no setter
Whether the animation is running in either direction.

### isCompleted
no setter
Whether the animation is stopped at the end.

### isDismissed
no setter
Whether the animation is stopped at the beginning.

### isForwardOrCompleted
no setter
{@template flutter.animation.AnimationStatus.isForwardOrCompleted}
Whether the current aim of the animation is toward completion.

Specifically, returns `true` for [AnimationStatus.forward] or [AnimationStatus.completed], and `false` for [AnimationStatus.reverse] or [AnimationStatus.dismissed].
{@endtemplate}

