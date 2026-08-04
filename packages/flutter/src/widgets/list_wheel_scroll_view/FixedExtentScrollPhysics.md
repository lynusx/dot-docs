---
title: FixedExtentScrollPhysics
slug: FixedExtentScrollPhysics-class
---

A snapping physics that always lands directly on items instead of anywhere within the scroll extent.

Behaves similarly to a slot machine wheel except the ballistics simulation never overshoots and rolls back within a single item if it's to settle on that item.

Must be used with a scrollable that uses a [FixedExtentScrollController].

Defers back to the parent beyond the scroll extents.

## 构造函数

### new

```dart
const FixedExtentScrollPhysics({ScrollPhysics? parent})
```

Creates a scroll physics that always lands on items.

