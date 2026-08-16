---
title: BlockSemantics
slug: BlockSemantics-class
---

一个丢弃同一语义容器中、在其之前绘制的所有组件语义的组件。

这对于向无障碍工具隐藏绘制在某个组件后面的组件很有用，例如一个提示框（alert）通常应禁止与位于其"后面"的任何组件交互（即使它们仍然部分可见）。类似地，打开的 [Drawer] 会阻止与抽屉外的任何组件交互。

另请参阅：

- [ExcludeSemantics]，它会丢弃其所有后代的全部语义。

## 构造函数

### new

```dart
const BlockSemantics({Key? key, bool blocking = true, Widget? child})
```

创建一个排除同一语义容器中、在其之前绘制的所有组件语义的组件。

## 实例属性

### blocking

该组件是否阻挡了同一语义容器中、在其之前绘制的所有组件的语义。
