---
title: EditableTextTapUpOutsideIntent
slug: EditableTextTapUpOutsideIntent-class
---

一个表示在文本框外部发生抬起点按的 [Intent]。

当 [EditableText.onTapUpOutside] 为 null 时，用户在已获得焦点的 [EditableText] 外部松开点按会触发此 Intent。

可以重写此 [Intent] 来修改默认行为——默认行为是在 web 平台上因触摸事件而取消焦点，在其他平台上则不做任何处理。

{@tool dartpad}
一个常见需求是在用户点按文本框外部时取消其焦点。出于用户体验的考虑，通常希望仅在用户点按文本框外部时才取消焦点，而在用户滚动时不取消。

要实现这一点，你可以重写 [EditableTextTapOutsideIntent] 和 [EditableTextTapUpOutsideIntent] 的默认行为，在决定是否取消焦点之前先检查指针按下事件与抬起事件之间的距离差。

** See code in examples/api/lib/widgets/text_editing_intents/editable_text_tap_up_outside_intent.0.dart **
{@end-tool}

另请参阅：

- [Action.overridable]，其中给出了如何使 [Action] 可被重写的示例。

## 构造函数

### new

```dart
const EditableTextTapUpOutsideIntent({
  required FocusNode focusNode,
  required PointerUpEvent pointerUpEvent,
})
```

创建一个 [EditableTextTapUpOutsideIntent]。

## 实例属性

### focusNode

此 [Intent] 的动作应作用于的 [FocusNode]。

### pointerUpEvent

触发此 [Intent] 的 [PointerUpEvent]。
