---
title: EditableTextTapOutsideIntent
slug: EditableTextTapOutsideIntent-class
---

一个表示在文本框外部发生点按的 [Intent]。

当 [EditableText.onTapOutside] 为 null 时，用户在已获得焦点的 [EditableText] 外部点按会触发此 Intent。

可以重写此 [Intent] 来修改默认行为——默认行为是在 web 平台上因触摸事件而取消焦点，在其他平台上则不做任何处理。

另请参阅：

- [Action.overridable]，其中给出了如何使 [Action] 可被重写的示例。

## 构造函数

### new

```dart
const EditableTextTapOutsideIntent({
  required FocusNode focusNode,
  required PointerDownEvent pointerDownEvent,
})
```

创建一个 [EditableTextTapOutsideIntent]。

## 实例属性

### focusNode

此 [Intent] 的动作应作用于的 [FocusNode]。

### pointerDownEvent

触发此 [Intent] 的 [PointerDownEvent]。
