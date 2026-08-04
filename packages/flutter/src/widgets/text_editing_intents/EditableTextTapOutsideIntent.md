---
title: EditableTextTapOutsideIntent
slug: EditableTextTapOutsideIntent-class
---

An [Intent] that represents a tap outside the field.

Invoked when the user taps outside the focused [EditableText] if [EditableText.onTapOutside] is null.

Override this [Intent] to modify the default behavior, which is to unfocus on a touch event on web and do nothing on other platforms.

See also:

- [Action.overridable] for an example on how to make an [Action] overridable.

## 构造函数

### new

```dart
const EditableTextTapOutsideIntent({
  required FocusNode focusNode,
  required PointerDownEvent pointerDownEvent,
})
```

Creates an [EditableTextTapOutsideIntent].

## 实例属性

### focusNode
The [FocusNode] that this [Intent]'s action should be performed on.

### pointerDownEvent
The [PointerDownEvent] that initiated this [Intent].

