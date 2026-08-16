---
title: GlobalKey
slug: GlobalKey-class
---

在整个应用中唯一的键。

全局键（global key）唯一地标识元素。全局键还能访问与这些元素关联的其他对象，例如 [BuildContext]。对于 [StatefulWidget]，全局键还能访问 [State]。

拥有全局键的组件，在从组件树中的一个位置移动到另一个位置时，会重新挂接（reparent）其子树。为了重新挂接子树，组件必须在从旧位置移除的同一个动画帧内到达其在树中的新位置。

使用全局键重新挂接一个 [Element] 相对代价较高，因为这个操作会触发对关联 [State] 及其所有子孙调用 [State.deactivate]，然后强制所有依赖于某个 [InheritedWidget] 的组件重建。

如果不需要上述任何特性，可以考虑改用 [Key]、[ValueKey]、[ObjectKey] 或 [UniqueKey]。

不能在树中同时包含两个拥有相同全局键的组件。这样做会在运行时触发断言失败。

## 常见陷阱

不应该在每次构建时都重新创建 GlobalKey。它们通常应该是生命周期较长的对象，例如由某个 [State] 对象持有。

在每次构建时都创建新的 GlobalKey，会丢弃与旧键关联的子树状态，并为新键创建一个全新的子树。这样做除了损害性能，还可能导致子树中组件出现意外行为。例如，子树中的 [GestureDetector] 将无法跟踪正在进行的手势，因为它会在每次构建时被重新创建。

更好的做法是，让一个 State 对象持有这个 GlobalKey，并在 build 方法之外实例化它，例如在 [State.initState] 中。

另请参阅：

- [Widget.key] 处的讨论：了解更多关于组件如何使用键的信息。

## 构造函数

### new

```dart
GlobalKey({String? debugLabel})
```

创建一个 [LabeledGlobalKey]，它是带有调试标签的 [GlobalKey]。

这个标签纯粹用于调试，不会用于比较键的标识。

### constructor

```dart
const GlobalKey.constructor()
```

创建一个不带标签的全局键。

供子类使用，因为工厂构造函数会遮蔽隐式构造函数。

## 实例属性

### currentContext

无设置方法
拥有此键的组件用于构建的构建上下文。

如果树中没有匹配此全局键的组件，则当前上下文为 null。

### currentState

无设置方法
树中当前拥有此全局键的组件所对应的 [State]。

在以下情况下当前状态为 null：（1）树中没有匹配此全局键的组件；（2）该组件不是 [StatefulWidget]；或者（3）关联的 [State] 对象不是 `T` 的子类型。

### currentWidget

无设置方法
树中当前拥有此全局键的组件。

如果树中没有匹配此全局键的组件，则当前组件为 null。
