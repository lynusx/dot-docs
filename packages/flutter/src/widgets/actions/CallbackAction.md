---
title: CallbackAction
slug: CallbackAction-class
---

一个接受回调进行配置的 [Action]，这样就不必仅仅为了调用某个回调而创建一个显式的 [Action] 子类。

另请参阅：

- [Shortcuts]：一个包含按键映射表的组件，用于查找按键组合以调用相应的动作。
- [Actions]：一个定义了 [Intent] 到 [Action] 映射关系的组件，允许为其后代重新定义动作。
- [ActionDispatcher]：一个接收 [Action] 并使用 [FocusNode] 作为上下文来调用它的类。

## 构造函数

### new

```dart
CallbackAction({required OnInvokeCallback<T> onInvoke})
```

[CallbackAction] 的构造函数。

给定的回调会被用作 [invoke] 的实现。

## 实例属性

### onInvoke

被调用时要执行的回调。

这实际上就是 [invoke] 的实现。
