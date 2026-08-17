---
title: MoveCursorHandler
slug: MoveCursorHandler-typedef
---

```dart
typedef MoveCursorHandler = void Function(bool extendSelection)
```

用于移动光标的 [SemanticsAction] 的签名。

如果 `extendSelection` 设置为 true，光标移动应扩展当前选区（如果当前没有选中内容，则开始一个新的选区）。

