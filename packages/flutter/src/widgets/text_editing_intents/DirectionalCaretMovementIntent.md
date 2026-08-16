---
title: DirectionalCaretMovementIntent
slug: DirectionalCaretMovementIntent-class
---

一个将插入符或选区移动到新位置的 [DirectionalTextEditingIntent]。

## 构造函数

### new

```dart
const DirectionalCaretMovementIntent(
  bool forward,
  bool collapseSelection, [
  bool collapseAtReversal = false,
  bool continuesAtWrap = false,
])
```

创建一个 [DirectionalCaretMovementIntent]。

## 实例属性

### collapseAtReversal

当选区方向本会发生反转时，是否要将其折叠。

例如，考虑 forward 为 true 且 extent 位于 base 之前的情况：如果 collapseAtReversal 为 true，选区会在 base 处折叠；如果为 false，extent 会被放置在换行处，从而使 base 和 offset 的顺序发生反转。

当 collapseSelection 为 true 时，此属性不能为 true。

### collapseSelection

移动完成后，此 [Intent] 是否应使选区折叠（从而变为一个插入符）。

当 [collapseSelection] 为 false 时，输入框通常只会把当前的 [TextSelection.extent] 移动到新位置，同时保持当前 [TextSelection.base] 的位置不变。

当 [collapseSelection] 为 true 时，输入框通常应把 [TextSelection.base] 和 [TextSelection.extent] 都移动到新位置。

### continuesAtWrap

是否在自动换行处继续移动到下一行。

如果为 true，当收到一个要移动到自动换行行的开头/结尾的 [Intent]，且选区已经位于该行的开头/结尾时，选区会被移动到下一行/上一行。如果为 false，选区会停留在自动换行处。
