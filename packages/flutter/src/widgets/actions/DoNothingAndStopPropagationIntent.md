---
title: DoNothingAndStopPropagationIntent
slug: DoNothingAndStopPropagationIntent-class
---

一个绑定到 [DoNothingAction] 的 [Intent]，但除了不执行任何操作外，还会阻止绑定到此意图的按键事件传播到焦点链中的其他按键事件处理器。

把 [DoNothingAndStopPropagationIntent] 附加到 [Shortcuts.shortcuts] 映射中，是禁用由组件树中更上层组件所定义的某个键盘快捷键的一种方式。此外，绑定的 [DoNothingAction] 的 [DoNothingAction.consumesKey] 会返回 false，这会导致绑定到此意图的按键被作为"未处理"传递给平台嵌入层，而不会传递给焦点链中其他的按键处理器（例如链上更上层的父级 `Shortcuts` 组件）。

此意图不可被继承。

另请参阅：

- [DoNothingIntent]：一个类似的意图，但它会处理该按键事件。

## 构造函数

### new

```dart
const DoNothingAndStopPropagationIntent()
```

创建一个 const 的 [DoNothingAndStopPropagationIntent]。
