---
title: FloatingHeaderSnapMode
slug: FloatingHeaderSnapMode-enum
---

Specifies how a partially visible [SliverFloatingHeader] animates into a view when a user scroll gesture ends.

During a user scroll gesture the header and the rest of the scrollable content move in sync. If the header is partially visible when the scroll gesture ends, [SliverFloatingHeader.snapMode] specifies if the header should [FloatingHeaderSnapMode.overlay] the scrollable's content as it expands until it's completely visible, or if the content should scroll out of the way as the header expands.

## 枚举值

### overlay
At the end of a user scroll gesture, the [SliverFloatingHeader] will expand over the scrollable's content.

### scroll
At the end of a user scroll gesture, the [SliverFloatingHeader] will expand and the scrollable's content will continue to scroll out of the way.

