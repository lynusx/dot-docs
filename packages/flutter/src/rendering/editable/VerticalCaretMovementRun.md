---
title: VerticalCaretMovementRun
slug: VerticalCaretMovementRun-class
---

当用户使用向上方向键或向下方向键在段落中导航时，光标应依次移动到的一系列连续 [TextPosition]。

{@template flutter.rendering.RenderEditable.verticalArrowKeyMovement}
当用户按下向上方向键或向下方向键时，在许多平台上（例如 macOS），光标会移动到上一行或下一行，同时保持其原始的水平位置。当光标遇到较短的行时，会移动到该行中最接近的水平位置，并在遇到足够长的行时恢复原始的水平位置。

此外，如果在光标已位于第一行时按下向上方向键，光标会移动到文档开头。如果接下来按下向下方向键，光标会恢复其原始的水平位置并移动到第二行。类似地，如果在光标已位于最后一行时按下向下方向键，光标会移动到文档末尾。

考虑一个左对齐的段落：aa| a aaa，其中光标最初位于第一行末尾。按一次向下方向键会将光标移动到第二行末尾，再按一次会移动到第三行第二个“a”之后。再次按下向下方向键，光标会移动到第三行末尾（文档末尾）。此时按下向上方向键，光标会移动到第二行末尾。

当文本布局发生变化（包括文本本身发生变化）时，或者当选区因其他输入事件或以编程方式发生变化时（例如用户按下向左方向键），垂直光标序列通常会被中断。
{@endtemplate}

[movePrevious] 方法将光标位置（即 [VerticalCaretMovementRun.current]）移动到上一行，如果光标已位于第一行，则该方法不执行任何操作并返回 false。类似地，[moveNext] 方法将光标移动到下一行，如果光标已位于最后一行，则返回 false。

[moveByOffset] 方法接收一个相对于当前位置的像素偏移量，用于向上或向下移动光标。

如果底层段落的布局发生变化，[isValid] 会变为 false，此时不得再使用该 [VerticalCaretMovementRun]。在调用 [movePrevious]、[moveNext] 和 [moveByOffset]，或访问 [current] 之前，必须先检查 [isValid]。

## 实例属性

### isValid

无 setter
此 [VerticalCaretMovementRun] 是否仍可继续。

如果底层文本布局未发生变化，则 [VerticalCaretMovementRun] 运行是有效的。

当 [isValid] 为 false 时，不得访问 [current] 值，也不得调用 [movePrevious]、[moveNext] 和 [moveByOffset]。

## 实例方法

### moveByOffset

```dart
bool moveByOffset(double offset)
```

按由像素 [offset] 决定的元素数量向前或向后移动。

如果 [offset] 为负数，则向后移动；否则向前移动。

如果成功，返回 true 并更新 [current]。

### movePrevious

```dart
bool movePrevious()
```

移回上一个元素。

如果成功，返回 true 并更新 [current]。
