---
title: Baseline
slug: Baseline-class
---

A widget that positions its child according to the child's baseline.

This widget shifts the child down such that the child's baseline (or the bottom of the child, if the child has no baseline) is [baseline] logical pixels below the top of this box, then sizes this box to contain the child. If [baseline] is less than the distance from the top of the child to the baseline of the child, then the child is top-aligned instead.

{@youtube 560 315 https://www.youtube.com/watch?v=8ZaFk0yvNlI}

See also:

- [Align], a widget that aligns its child within itself and optionally sizes itself based on the child's size.
- [Center], a widget that centers its child within itself.
- The [catalog of layout widgets](https://flutter.dev/widgets/layout/).

## 构造函数

### new

```dart
const Baseline({
  Key? key,
  required double baseline,
  required TextBaseline baselineType,
  Widget? child,
})
```

Creates a widget that positions its child according to the child's baseline.

## 实例属性

### baseline
The number of logical pixels from the top of this box at which to position the child's baseline.

### baselineType
The type of baseline to use for positioning the child.

