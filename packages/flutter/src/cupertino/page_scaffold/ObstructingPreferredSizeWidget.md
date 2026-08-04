---
title: ObstructingPreferredSizeWidget
slug: ObstructingPreferredSizeWidget-class
---

Widget that has a preferred size and reports whether it fully obstructs widgets behind it.

Used by [CupertinoPageScaffold] to either shift away fully obstructed content or provide a padding guide to partially obstructed content.

## 实例方法

### shouldFullyObstruct

```dart
bool shouldFullyObstruct(BuildContext context)
```

If true, this widget fully obstructs widgets behind it by the specified size.

If false, this widget partially obstructs.

