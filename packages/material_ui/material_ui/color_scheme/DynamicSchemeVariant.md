---
title: DynamicSchemeVariant
slug: DynamicSchemeVariant-enum
---

[ColorScheme.fromSeed] 中用于构建 [ColorScheme] 的算法。

`tonalSpot` 变体构建默认的 Material 配色方案颜色。这些颜色会被映射到浅色或深色色调，以在前景和背景元素之间实现具有充分对比度、且在视觉上易于访问的颜色搭配。

在某些情况下，色调可能导致颜色无法呈现出预期效果，例如某种颜色过浅、不足以提供无障碍访问所需的对比度。颜色保真度（`DynamicSchemeVariant.fidelity`）是一项功能，它会在这些情况下调整色调，在不损害视觉对比度的前提下呈现出预期的视觉效果。

## 枚举值

### tonalSpot

Material 主题颜色的默认值。构建低色度的柔和调色板。

### fidelity

即使种子颜色非常鲜艳（色度很高），生成的调色板也会与种子颜色相匹配。

### monochrome

所有颜色均为灰阶，没有色度。

### neutral

接近灰阶，带有一丝色度。

### vibrant

柔和色系、高色度的调色板。主色调色板的色度达到最大值。如果希望令牌（token）根据调色板的鲜艳程度调整自身色调，请改用 `fidelity`。

### expressive

柔和色系、中等色度的调色板。为增加多样性，主色调色板的色相与种子颜色不同。

### content

与 `fidelity` 几乎相同。令牌（token）和调色板与种子颜色相匹配。[ColorScheme.primaryContainer] 即为种子颜色，并经过调整以确保与表面（surface）之间的对比度。第三色调色板是种子颜色的类似色。

### rainbow

一种活泼的主题——种子颜色的色相不会出现在主题中。

### fruitSalad

一种活泼的主题——种子颜色的色相不会出现在主题中。
