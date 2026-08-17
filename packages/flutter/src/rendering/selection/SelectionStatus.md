---
title: SelectionStatus
slug: SelectionStatus-enum
---

表示是否存在选区，以及该选区是否折叠的状态。

折叠选区是指选区的起始和结束位置相同。

## 枚举值

### uncollapsed

选区未折叠。

例如，若用 `{}` 表示选区边缘：'ab{cd}' 的折叠状态为 [uncollapsed]，'{abcd}' 的折叠状态也为 [uncollapsed]。

### collapsed

选区已折叠。

例如，若用 `{}` 表示选区边缘：'ab{}cd' 的折叠状态为 [collapsed]，'{}abcd' 的折叠状态为 [collapsed]，'abcd{}' 的折叠状态也为 [collapsed]。

### none

没有选区。
