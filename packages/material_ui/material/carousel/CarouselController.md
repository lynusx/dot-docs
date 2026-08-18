---
title: CarouselController
slug: CarouselController-class
---

A controller for [CarouselView].

Using a carousel controller helps to show the first visible item on the carousel list.

## 构造函数

### new

```dart
CarouselController({int initialItem = 0})
```

Creates a carousel controller.

## 实例属性

### initialItem

The item that expands to the maximum size when first creating the [CarouselView].

### leadingItem

no setter
The current leading item index in the [CarouselView].

{@macro flutter.material.CarouselView.onIndexChanged}

## 实例方法

### animateToItem

```dart
Future<void> animateToItem(
  int index, {
  Duration duration = const Duration(milliseconds: 300),
  Curve curve = Curves.ease,
})
```

Animates the controlled carousel to the given item index.

For [CarouselView], this will scroll the carousel so the item at [index] becomes the leading item.

If the [index] is less than 0, the carousel will scroll to the first item. If the [index] is greater than the number of items, the carousel will scroll to the last item.

For [CarouselView.weighted], animates to make the item at [index] occupy the primary, most prominent position determined by the largest weight in `flexWeights`.

The animation uses the provided [Duration] and [Curve]. The returned [Future] completes when the animation finishes.

The [Duration] defaults to 300 milliseconds and [Curve] defaults to [Curves.ease].

When [CarouselView.infinite] is true, the animation always scrolls forward to reach the target item, even if the item is closer in the backward direction.

Does nothing if the carousel is not attached to this controller.
