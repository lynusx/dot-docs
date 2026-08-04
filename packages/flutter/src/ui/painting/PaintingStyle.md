---
title: PaintingStyle
slug: PaintingStyle-enum
---

Strategies for painting shapes and paths on a canvas.

See [Paint.style].

## 枚举值

### fill
Apply the [Paint] to the inside of the shape. For example, when applied to the [Canvas.drawCircle] call, this results in a disc of the given size being painted.

### stroke
Apply the [Paint] to the edge of the shape. For example, when applied to the [Canvas.drawCircle] call, this results is a hoop of the given size being painted. The line drawn on the edge will be the width given by the [Paint.strokeWidth] property.

