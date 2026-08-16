---
title: ExpandSelectionToLineBreakIntent
slug: ExpandSelectionToLineBreakIntent-class
---

将当前选区扩展到由 [forward] 指定方向上最近的换行处。

base 和 extent 中距离换行处更近的那一个会被移动。选区永远不会缩小。

这一行为在 MacOS 上很常见。

另请参阅：

[ExtendSelectionToLineBreakIntent]，与此类似，但总是移动 extent。

## 构造函数

### new

```dart
const ExpandSelectionToLineBreakIntent({required bool forward})
```

创建一个 [ExpandSelectionToLineBreakIntent]。
