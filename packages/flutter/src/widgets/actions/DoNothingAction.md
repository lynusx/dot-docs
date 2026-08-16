---
title: DoNothingAction
slug: DoNothingAction-class
---

一个被调用时不执行任何操作的 [Action]。

把 [DoNothingAction] 附加到 [Actions.actions] 映射中，是禁用由组件树中更上层组件所定义的某个动作的一种方式。

如果 [consumesKey] 返回 false，那么此动作不仅不会执行任何操作，还会阻止触发它的按键事件继续传播到焦点链中的其他组件，并告知嵌入层该按键未被处理，从而允许文本输入框或其他非 Flutter 元素接收该按键事件。[consumesKey] 的返回值可以通过构造函数的 `consumesKey` 参数来设置。

此动作可以绑定到任意 [Intent]。

另请参阅：

- [DoNothingIntent]：一个可绑定到 [Shortcuts] 组件中某个 [KeySet] 上、用于不执行任何操作的意图。
- [DoNothingAndStopPropagationIntent]：一个可绑定到 [Shortcuts] 组件中某个 [KeySet] 上、既不执行任何操作、又会阻止按键事件传播到焦点链中其他按键处理器的意图。

## 构造函数

### new

```dart
DoNothingAction({bool consumesKey = true})
```

创建一个 [DoNothingAction]。

可选参数 [consumesKey] 默认为 true。
