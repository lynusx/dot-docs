---
title: FloatingHeaderSnapMode
slug: FloatingHeaderSnapMode-enum
---

指定当用户滚动手势结束时，一个部分可见的 [SliverFloatingHeader] 应如何以动画形式进入视图。

在用户滚动手势期间，header 与其余可滚动内容会同步移动。如果滚动手势结束时 header 只是部分可见，[SliverFloatingHeader.snapMode] 会指定 header 在展开至完全可见的过程中是应该 [FloatingHeaderSnapMode.overlay]（覆盖）可滚动内容，还是应该让内容随 header 展开而让开。

## 枚举值

### overlay

在用户滚动手势结束时，[SliverFloatingHeader] 会展开并覆盖在可滚动内容之上。

### scroll

在用户滚动手势结束时，[SliverFloatingHeader] 会展开，可滚动内容会继续滚动让开。
