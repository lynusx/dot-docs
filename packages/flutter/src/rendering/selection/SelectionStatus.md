---
title: SelectionStatus
slug: SelectionStatus-enum
---

The status that indicates whether there is a selection and whether the selection is collapsed.

A collapsed selection means the selection starts and ends at the same location.

## 枚举值

### uncollapsed
The selection is not collapsed.

For example if `{}` represent the selection edges: 'ab{cd}', the collapsing status is [uncollapsed]. '{abcd}', the collapsing status is [uncollapsed].

### collapsed
The selection is collapsed.

For example if `{}` represent the selection edges: 'ab{}cd', the collapsing status is [collapsed]. '{}abcd', the collapsing status is [collapsed]. 'abcd{}', the collapsing status is [collapsed].

### none
No selection.

