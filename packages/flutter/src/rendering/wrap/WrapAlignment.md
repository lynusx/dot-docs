---
title: WrapAlignment
slug: WrapAlignment-enum
---

How [Wrap] should align objects.

Used both to align children within a run in the main axis as well as to align the runs themselves in the cross axis.

## 枚举值

### start
Place the objects as close to the start of the axis as possible.

If this value is used in a horizontal direction, a [TextDirection] must be available to determine if the start is the left or the right.

If this value is used in a vertical direction, a [VerticalDirection] must be available to determine if the start is the top or the bottom.

### end
Place the objects as close to the end of the axis as possible.

If this value is used in a horizontal direction, a [TextDirection] must be available to determine if the end is the left or the right.

If this value is used in a vertical direction, a [VerticalDirection] must be available to determine if the end is the top or the bottom.

### center
Place the objects as close to the middle of the axis as possible.

### spaceBetween
Place the free space evenly between the objects.

### spaceAround
Place the free space evenly between the objects as well as half of that space before and after the first and last objects.

### spaceEvenly
Place the free space evenly between the objects as well as before and after the first and last objects.

