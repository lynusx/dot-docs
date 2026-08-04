---
title: lerpFontVariations
slug: lerpFontVariations-function
---

```dart
List<FontVariation>? lerpFontVariations(
  List<FontVariation>? a,
  List<FontVariation>? b,
  double t,
)
```

Interpolate between two lists of [FontVariation] objects.

Variations are paired by axis, and interpolated using [FontVariation.lerp].

Entries that are only present in one list are animated using a step-function at t=0.5 that enables or disables the variation. This can be jarring and largely defeats the point of animating font variations. For best results, specify the same axes in both lists, and for best performance, specify them in the same order.

## Performance details

This algorithm is O(N), but the constant factor varies based on the input, and that is probably more important (because typically N is going to be tiny, like 1 or 2; at the time of writing, there are only about five defined axes that fonts typically use!).

It is fastest when the lists contain the same axes ([FontVariation.axis]) in the same order. The result is again in the same order, and no attempt is made to detect or remove duplicates in this process. This is, by far, the recommended way to use this algorithm.

When the order of items in the two input lists vary, the constant factor increases substantially, as it involves creating two maps and a set, inserting every variation in both lists into the maps and the set, and then iterating over them to recreate the list.

In this case, the resulting order is arbitrary. Duplicates are dropped; in each list, the last [FontVariation] for any particular axis is the one used to compute the value for that axis. Values that only appear on one side are interpolated using [FontVariation.lerp] against a null value, and resulting null values are omitted from the resulting list.

When the lists begin with matching pairs of axes, the fast algorithm is used up to the point where the lists diverge, and the more expensive algorithm is used on the remaining entries.

See also:

- [TextStyle.lerp], which uses this function to handle [TextStyle.fontVariations].

