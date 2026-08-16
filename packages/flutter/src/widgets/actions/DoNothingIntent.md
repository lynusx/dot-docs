---
title: DoNothingIntent
slug: DoNothingIntent-class
---

一个绑定到 [DoNothingAction] 的 [Intent]。

把 [DoNothingIntent] 附加到 [Shortcuts] 映射中，是禁用由组件树中更上层组件所定义的某个键盘快捷键、并消费掉通过该快捷键触发的按键事件的一种方式。

此意图不可被继承。

另请参阅：

- [DoNothingAndStopPropagationIntent]：一个类似的意图，它不会处理该按键事件，但仍会阻止它被传递给焦点链中的其他按键处理器。

## 构造函数

### new

```dart
const DoNothingIntent()
```

创建一个 const 的 [DoNothingIntent]。
