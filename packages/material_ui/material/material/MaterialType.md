---
title: MaterialType
slug: MaterialType-enum
---

The various kinds of material in Material Design. Used to configure the default behavior of [Material] widgets.

See also:

- [Material], in particular [Material.type].
- [kMaterialEdges]

## 枚举值

### canvas

Rectangle using default theme canvas color.

### card

Rounded edges, card theme color.

### circle

A circle, no color by default (used for floating action buttons).

### button

Rounded edges, no color by default (used for [MaterialButton] buttons).

### transparency

A transparent piece of material that draws ink splashes and highlights.

While the material metaphor describes child widgets as printed on the material itself and do not hide ink effects, in practice the [Material] widget draws child widgets on top of the ink effects. A [Material] with type transparency can be placed on top of opaque widgets to show ink effects on top of them.

Prefer using the [Ink] widget for showing ink effects on top of opaque widgets.
