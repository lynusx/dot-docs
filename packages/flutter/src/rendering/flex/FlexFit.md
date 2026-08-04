---
title: FlexFit
slug: FlexFit-enum
---

How the child is inscribed into the available space.

See also:

- [RenderFlex], the flex render object.
- [Column], [Row], and [Flex], the flex widgets.
- [Expanded], the widget equivalent of [tight].
- [Flexible], the widget equivalent of [loose].

## 枚举值

### tight
The child is forced to fill the available space.

The [Expanded] widget assigns this kind of [FlexFit] to its child.

### loose
The child can be at most as large as the available space (but is allowed to be smaller).

The [Flexible] widget assigns this kind of [FlexFit] to its child.

