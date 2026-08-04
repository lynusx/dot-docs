---
title: TextGranularity
slug: TextGranularity-enum
---

The unit of how selection handles move in text.

The [GranularlyExtendSelectionEvent] uses this enum to describe how [Selectable] should extend its selection.

## 枚举值

### character
Treats each character as an atomic unit when moving the selection handles.

### word
Treats word as an atomic unit when moving the selection handles.

### paragraph
Treats a paragraph as an atomic unit when moving the selection handles.

### line
Treats each line break as an atomic unit when moving the selection handles.

### document
Treats the entire document as an atomic unit when moving the selection handles.

