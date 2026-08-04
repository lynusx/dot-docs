---
title: TweenSequenceItem
slug: TweenSequenceItem-class
---

A simple holder for one element of a [TweenSequence].

## 构造函数

### new

```dart
const TweenSequenceItem({
  required Animatable<T> tween,
  required double weight,
})
```

Construct a TweenSequenceItem.

The [weight] must be greater than 0.0.

## 实例属性

### tween
Defines the value of the [TweenSequence] for the interval within the animation's duration indicated by [weight] and this item's position in the list of items.

{@tool snippet}

The value of this item can be "curved" by chaining it to a [CurveTween]. For example to create a tween that eases from 0.0 to 10.0:

```dart
Tween<double>(begin: 0.0, end: 10.0)
  .chain(CurveTween(curve: Curves.ease))
```
{@end-tool}

### weight
An arbitrary value that indicates the relative percentage of a [TweenSequence] animation's duration when [tween] will be used.

The percentage for an individual item is the item's weight divided by the sum of all of the items' weights.

