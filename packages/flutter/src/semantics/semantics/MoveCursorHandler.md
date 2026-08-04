---
title: MoveCursorHandler
slug: MoveCursorHandler-typedef
---

```dart
typedef MoveCursorHandler = void Function(bool extendSelection)
```

Signature for [SemanticsAction]s that move the cursor.

If `extendSelection` is set to true the cursor movement should extend the current selection or (if nothing is currently selected) start a selection.

