---
title: TextSelectionHandleType
slug: TextSelectionHandleType-enum
---

The type of selection handle to be displayed.

With mixed-direction text, both handles may be the same type. Examples:

- LTR text: 'the &lt;quick brown&gt; fox':

The '&lt;' is drawn with the [left] type, the '&gt;' with the [right]

- RTL text: 'XOF &lt;NWORB KCIUQ&gt; EHT':

Same as above.

- mixed text: '&lt;the NWOR&lt;B KCIUQ fox'

Here 'the QUICK B' is selected, but 'QUICK BROWN' is RTL. Both are drawn with the [left] type.

See also:

- [TextDirection], which discusses left-to-right and right-to-left text in more detail.

## 枚举值

### left
The selection handle is to the left of the selection end point.

### right
The selection handle is to the right of the selection end point.

### collapsed
The start and end of the selection are co-incident at this point.

