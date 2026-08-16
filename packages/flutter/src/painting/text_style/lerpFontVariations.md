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

在两个 [FontVariation] 对象列表之间进行插值。

变体会按轴配对，并使用 [FontVariation.lerp] 进行插值。

只出现在一个列表中的条目，会使用一个在 t=0.5 处启用或禁用该变体的阶跃函数进行动画处理。这可能会显得突兀，很大程度上违背了对字体变体做动画的初衷。为获得最佳效果，应在两个列表中指定相同的轴；为获得最佳性能，应以相同的顺序指定它们。

## 性能细节

此算法的时间复杂度为 O(N)，但常数因子会随输入而变化，这一点可能更为重要（因为通常 N 会非常小，比如 1 或 2；截至撰写本文时，字体通常使用的已定义轴只有大约 5 个）。

当两个列表以相同顺序包含相同的轴（[FontVariation.axis]）时，速度最快。结果也会保持相同的顺序，且在此过程中不会尝试检测或移除重复项。这是目前推荐使用此算法的方式。

当两个输入列表中条目的顺序不同时，常数因子会大幅增加，因为此时需要创建两个映射和一个集合，将两个列表中的每个变体都插入这些映射和集合中，然后遍历它们以重新生成列表。

在这种情况下，最终结果的顺序是任意的。重复项会被丢弃；在每个列表中，针对某个特定轴，会使用该轴最后一个 [FontVariation] 来计算该轴的值。只出现在一侧的值会与 null 值一起使用 [FontVariation.lerp] 进行插值，插值结果为 null 的值会从最终列表中省略。

当两个列表开头的轴能够匹配时，会在两者出现分歧之前使用快速算法，其余条目则使用开销更大的算法处理。

另请参阅：

- [TextStyle.lerp]，使用此函数处理 [TextStyle.fontVariations]。
