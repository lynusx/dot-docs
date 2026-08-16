---
title: ScrollPositionAlignmentPolicy
slug: ScrollPositionAlignmentPolicy-enum
---

应用 [ScrollPosition.ensureVisible] 的 `alignment` 参数时所使用的策略。

## 枚举值

### explicit

使用 [ScrollPosition.ensureVisible] 的 `alignment` 属性来决定可见对象的对齐位置。

### keepVisibleAtEnd

找到滚动容器的底边，如有必要，滚动该容器以显示该对象的底部。

例如，先找到滚动容器的底边。如果条目的底边位于滚动容器底边的下方，就滚动该条目，使其底部刚好可见。如果整个条目已经可见，则不做任何操作。

### keepVisibleAtStart

找到滚动容器的顶边，如有必要，滚动该容器以显示该对象的顶部。

例如，先找到滚动容器的顶边。如果条目的顶边位于滚动容器顶边的上方，就滚动该条目，使其顶部刚好可见。如果整个条目已经可见，则不做任何操作。
