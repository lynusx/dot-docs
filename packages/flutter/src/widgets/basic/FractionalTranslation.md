---
title: FractionalTranslation
slug: FractionalTranslation-class
---

Applies a translation transformation before painting its child.

The translation is expressed as a [Offset] scaled to the child's size. For example, an [Offset] with a `dx` of 0.25 will result in a horizontal translation of one quarter the width of the child.

Hit tests will only be detected inside the bounds of the [FractionalTranslation], even if the contents are offset such that they overflow.

See also:

- [Transform], which applies an arbitrary transform to its child widget at paint time.
- [Transform.translate], which applies an absolute offset translation transformation instead of an offset scaled to the child.
- The [catalog of layout widgets](https://flutter.dev/widgets/layout/).

## 构造函数

### new

```dart
const FractionalTranslation({
  Key? key,
  required Offset translation,
  bool transformHitTests = true,
  Widget? child,
})
```

Creates a widget that translates its child's painting.

## 实例属性

### transformHitTests
Whether to apply the translation when performing hit tests.

### translation
The translation to apply to the child, scaled to the child's size.

For example, an [Offset] with a `dx` of 0.25 will result in a horizontal translation of one quarter the width of the child.

