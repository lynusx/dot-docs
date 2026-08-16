---
title: Intent
slug: Intent-class
---

一个表示 [Action] 特定配置的抽象类。

这个类就是 [Shortcuts.shortcuts] 这个 Map 的值类型，[ActionDispatcher] 用它来查找并调用某个动作，把这个对象交给该动作以便从中提取配置信息。

另请参阅：

- [Shortcuts]：一个用于把按键组合绑定到 [Intent] 的组件。
- [Actions]：一个用于把 [Intent] 映射到 [Action] 的组件。
- [Actions.invoke]：使用最紧密包裹给定 [BuildContext] 的 [Actions] 组件，调用与指定 [Intent] 关联的动作。

## 构造函数

### new

```dart
const Intent()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

## 静态属性

### doNothing

一个映射到 [DoNothingAction] 的意图，顾名思义，它不执行任何操作。

在 [WidgetsApp] 中，此 Intent 被映射到一个不执行任何操作的动作，因此可以把它绑定到 [Shortcuts] 组件中的某个按键上，用来禁用层级结构中更上层所设置的按键绑定。
