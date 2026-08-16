---
title: InheritedNotifier
slug: InheritedNotifier-class
---

一个用于 [Listenable] [notifier] 的 inherited widget，当 [notifier] 被触发时会更新其依赖者。

这是 [InheritedWidget] 的一个变体，专门用于 [Listenable] 的子类，例如 [ChangeNotifier] 或 [ValueNotifier]。

每当 [notifier] 发出通知，或 [notifier] 的标识发生变化时，依赖者都会收到通知。

多次通知会被合并，因此即使 [notifier] 在两帧之间多次触发，依赖者也只会重建一次。

通常会为该类创建一个子类，并提供一个 `of` 静态方法，在其中以该子类为目标调用 [BuildContext.dependOnInheritedWidgetOfExactType]。

[updateShouldNotify] 方法也可以被重写，以在 [notifier] 本身发生变化的情况下改变判断逻辑。当 [notifier] 发生变化时，[updateShouldNotify] 方法会以旧的 [notifier] 作为参数被调用。当它返回 true 时，依赖者会被标记为需要在本帧重建。

{@tool dartpad}
此示例展示了三个旋转的方块，它们使用某个祖先 [InheritedNotifier]（`SpinModel`）上 notifier 的值来确定各自的旋转角度。该 [InheritedNotifier] 不需要了解其子组件，而 `notifier` 参数也不必是一个动画控制器，它可以是任何实现了 [Listenable] 的对象（例如 [ChangeNotifier]）。

`SpinModel` 类同样可以监听另一个是 [Listenable] 的对象（比如一个单独保存输入或数据模型值的对象），并从中获取值。后代组件也不需要持有该 [InheritedNotifier] 的实例才能使用它，它们只需知道自己的祖先中存在这样一个实例即可。这有助于将组件与其模型解耦。

** See code in examples/api/lib/widgets/inherited_notifier/inherited_notifier.0.dart **
{@end-tool}

另请参阅：

- [Animation]，[Listenable] 的一种实现，每帧都会跳动以更新一个值。
- [ViewportOffset] 或其子类 [ScrollPosition]，它们是 [Listenable] 的实现，在视图滚动时触发。
- [InheritedWidget]，一种仅在其值发生变化时才通知依赖者的 inherited widget。
- [InheritedModel]，一种允许客户端订阅值的某些子部分变化的 inherited widget。

## 构造函数

### new

```dart
const InheritedNotifier({Key? key, T? notifier, required Widget child})
```

创建一个 inherited widget，在 [notifier] 发出通知时更新其依赖者。

## 实例属性

### notifier

要监听的 [Listenable] 对象。

每当该对象发出变化通知时，此组件的依赖者就会被触发。

默认情况下，每当 [notifier] 发生变化（包括变为 null 或从 null 变化）时，如果旧的 notifier 与新的 notifier 不相等（通过 `==` 运算符判断），就会发送通知。可以通过重写 [updateShouldNotify] 来改变此行为。

当 [notifier] 为 null 时，不会发送任何通知，因为 null 对象本身无法发送通知。
