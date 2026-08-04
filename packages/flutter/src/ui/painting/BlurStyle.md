---
title: BlurStyle
slug: BlurStyle-enum
---

Styles to use for blurs in [MaskFilter] objects.

## 枚举值

### normal
Fuzzy inside and outside. This is useful for painting shadows that are offset from the shape that ostensibly is casting the shadow.

### solid
Solid inside, fuzzy outside. This corresponds to drawing the shape, and additionally drawing the blur. This can make objects appear brighter, maybe even as if they were fluorescent.

### outer
Nothing inside, fuzzy outside. This is useful for painting shadows for partially transparent shapes, when they are painted separately but without an offset, so that the shadow doesn't paint below the shape.

### inner
Fuzzy inside, nothing outside. This can make shapes appear to be lit from within.

