---
title: Action
slug: Action-class
---

要执行的动作或命令的基类。

{@youtube 560 315 https://www.youtube.com/watch?v=XawP1i314WM}

[Action] 通常是作为用户操作的结果而被调用的。例如，[Shortcuts] 组件会把一个键盘快捷键映射为一个 [Intent]，再交给 [ActionDispatcher] 把该 [Intent] 映射到某个 [Action] 并调用它。

[ActionDispatcher] 可以在主焦点上调用 [Action]，也可以不考虑焦点直接调用。

### Action 重写

在用叶子组件构建更特化的组件时，有时需要改变叶子组件中定义的某个 [Intent] 的默认处理方式。例如，[TextField] 的 [SelectAllTextIntent] 默认会选中其当前包含的文本，但在一个由 3 个不同 [TextField]（区号、前缀和后四位）组成的美国电话号码组件中，[SelectAllTextIntent] 应该选中全部 3 个 [TextField] 中的文本。

可重写的 [Action] 是通过 [Action.overridable] 构造函数创建的一种特殊 [Action]。它持有一个默认 [Action]，以及一个可为空的重写 [Action]。如果重写存在，它的行为与该重写相同；否则就沿用其 `defaultAction` 的行为。

[Action.overridable] 构造函数创建的可重写 [Action] 会使用 [BuildContext] 在其祖先 [Actions] 组件中查找合适的重写。这可用于在创建通用叶子组件时提供一个默认实现，之后在基于该叶子组件构建更特化的组件时再进行重写。以上面的 [TextField] 为例，[TextField] 组件使用可重写的 [Action] 为 [SelectAllTextIntent] 提供了一个合理的默认行为，同时仍允许应用开发者在添加一个把 [SelectAllTextIntent] 映射到另一个 [Action] 的祖先 [Actions] 组件后改变这一行为。

详细说明请参阅文章 [Using Actions and Shortcuts](https://flutter.dev/to/actions-shortcuts)。

另请参阅：

- [Shortcuts]：一个包含按键映射表的组件，用于查找按键组合以调用相应的动作。
- [Actions]：一个定义了 [Intent] 到 [Action] 映射关系的组件，允许为其后代重新定义动作。
- [ActionDispatcher]：一个接收 [Action] 并调用它、同时传入给定 [Intent] 的类。
- [Action.overridable]：展示如何使一个 [Action] 可被重写的示例。

## 构造函数

### new

```dart
Action()
```

创建一个 [Action]。

### overridable

```dart
Action.overridable({
  required Action<T> defaultAction,
  required BuildContext context,
})
```

创建一个可被重写的 [Action]：如果在给定 [context] 中存在处理同一个 [Intent] 的最近祖先 [Action]，则该 [Action] 会被那个祖先重写。

调用时，得到的 [Action] 会尝试在给定的 `context` 中查找处理与 `defaultAction` 相同类型 [Intent] 的最近 [Action]，然后调用其 [Action.invoke] 方法。如果找不到任何重写 [Action]，则调用 `defaultAction`。

可重写的动作如果存在重写，就会把一切都委托给该重写；否则就沿用其 `defaultAction` 的行为。因此，重写方对是否以及如何处理 [Intent]、或是否消费某个按键事件拥有完全的控制权。重写 [Action] 的 [callingAction] 属性会被设置为它当前所重写的那个 [Action]，从而使其能够访问默认行为。示例见 [callingAction] 属性。

`context` 参数是用来查找重写对象的 [BuildContext]，通常是包含此可重写 [Action] 的 [Actions] 组件之上的某个 [BuildContext]。

`defaultAction` 参数是在 `context` 中找不到处理同一类型 [Intent] 的祖先 [Action] 时要调用的 [Action]。

这在以下场景中很有用：在叶子组件中提供一组默认 [Action]，以便进一步重写，或者让 [Intent] 传播到同样支持该 [Intent] 的父组件。

{@tool dartpad}
本示例展示如何实现一个简单的 `CopyableText` 组件，它会在按下 Ctrl-C 时把自身内容复制到剪贴板。

如果 `CopyableText` 是以包的形式提供的，使用该组件的开发者可能想改变复制的处理方式。作为包的作者，你可以把相应的 [Action] 设为可重写来实现这一点。在示例代码的第二部分，用三个 `CopyableText` 组件构建了一个验证码组件，它重写了"复制"动作，将三个 `CopyableText` 组件中的数字合并后再复制。

** See code in examples/api/lib/widgets/actions/action.action_overridable.0.dart **
{@end-tool}

## 实例属性

### callingAction

无设置方法
被此 [Action] 重写的那个 [Action]。

[Action.overridable] 构造函数创建的可重写 [Action] 允许自身被最近的祖先 [Action] 重写，并在找不到任何重写时回退到自己的 `defaultAction`。当存在重写时，可重写的 [Action] 会把所有收到的方法调用转发给该重写，并允许重写通过其 [callingAction] 属性访问 `defaultAction`。

在把调用转发给重写之前，可重写的 [Action] 负责把 [callingAction] 设置为其 `defaultAction`；使用 [Action.overridable] 创建的可重写 [Action] 已经处理好了这一点。

只有当此 [Action] 是 [callingAction] 的重写，且当前正是从 [callingAction] 被调用时，此属性才不为 null。

调用 [callingAction] 的方法或访问其属性是被允许的，不会引发无限循环或无限递归。

{@tool snippet}
下面是一个处理 [PasteTextIntent] 的 `Action` 示例，其行为与可重写的动作大致相同。在这个 `Action` 的实现中调用 `callingAction?.isActionEnabled` 是没问题的。

```dart
class MyPasteAction extends Action<PasteTextIntent> {
  @override
  Object? invoke(PasteTextIntent intent) {
    print(intent);
    return callingAction?.invoke(intent);
  }

  @override
  bool get isActionEnabled => callingAction?.isActionEnabled ?? false;

  @override
  bool consumesKey(PasteTextIntent intent) => callingAction?.consumesKey(intent) ?? false;
}
```

{@end-tool}

### intentType

无设置方法
获取此动作所响应的意图类型。

### isActionEnabled

无设置方法
此 [Action] 本身是否处于启用状态。

如果 [isActionEnabled] 为 false，则此 [Action] 对任何给定的 [Intent] 都是禁用的。如果启用状态发生变化，重写的子类必须调用 [notifyActionListeners] 来通知所有监听器该变化。

对于可重写的 `Action`，访问此属性会在该可重写 `Action` 的 `lookupContext` 上建立一个依赖关系。

## 实例方法

### addActionListener

```dart
void addActionListener(ActionListenerCallback listener)
```

注册一个回调，用于监听此动作状态的变化。

如果调用此方法，就必须以相同的次数调用 [removeActionListener]，否则会造成内存泄漏。为了帮助管理并避免内存泄漏，强烈建议使用 [ActionListener] 组件在合适的时机注册和注销监听器。

{@template flutter.widgets.Action.addActionListener}
如果同一个监听器被添加了两次，并且在一次迭代过程中（即响应某次通知时）只被移除一次，那么它仍然会被再次调用。反之，如果它被移除的次数与注册的次数相同，就不会再被调用。这种看似奇怪的行为是因为 [Action] 无法判断正在移除的是哪一个监听器（因为它们是完全相同的），所以在得知仍有监听器处于注册状态时，会保守地继续调用所有监听器。

当在两个各自把所有注册都转发给同一个上游对象的独立对象上注册监听器时，可能会意外观察到这种令人意外的行为。
{@endtemplate}

### consumesKey

```dart
bool consumesKey(T intent)
```

指示当此动作通过按键事件被调用时，是否应把映射到此动作的按键事件视为已"处理"。

如果按键被处理，焦点链上的其他按键事件处理器将不会收到该事件。

如果按键事件未被处理，它会被传回引擎并继续在那里被处理，从而使文本框和非 Flutter 组件也能收到该按键事件。

默认实现返回 true。

### invoke

```dart
Object? invoke(T intent)
```

在动作要被执行时调用。

当动作通过 [Actions.invoke] 被调用，或直接使用 [ActionDispatcher.invokeAction] 调用时，此方法会被 [ActionDispatcher] 调用。

此方法只应由 [ActionDispatcher] 或其子类调用，且仅在 [isEnabled] 为 true 时调用。

重写此方法时，返回值可以是任意 [Object]；但把重写的返回类型改为与实际返回值匹配的类型，能提供更好的类型安全性。

例如，如果对 [invoke] 的重写返回一个 `int`，可能会这样定义：

```dart
class IncrementIntent extends Intent {
  const IncrementIntent({required this.index});

  final int index;
}

class MyIncrementAction extends Action<IncrementIntent> {
  @override
  int invoke(IncrementIntent intent) {
    return intent.index + 1;
  }
}
```

要接收调用某个动作的结果，必须通过 [Actions.invoke] 调用它，或使用 [ActionDispatcher] 调用它。通过 [Shortcuts] 组件调用的动作，其返回值会被忽略。

如果动作的行为依赖于 [BuildContext]，应改为继承 [ContextAction] 而不是 [Action]。

### isEnabled

```dart
bool isEnabled(T intent)
```

如果该动作已启用并已准备好被调用，则返回 true。

[ActionDispatcher] 会在尝试调用该动作之前调用此方法。

如果动作的启用状态依赖于 [BuildContext]，应改为继承 [ContextAction] 而不是 [Action]。

### notifyActionListeners

```dart
void notifyActionListeners()
```

调用所有已注册的监听器。

子类应在对象发生变化时调用此方法，以通知可能持有该对象的所有客户端。在本次迭代过程中新添加的监听器不会被访问；在本次迭代过程中被移除的监听器，移除之后也不会再被访问。

监听器抛出的异常会被捕获，并通过 [FlutterError.reportError] 上报。

在重入式地移除一个已被多次注册的监听器时（例如响应某次通知时），可能会出现令人意外的行为。相关讨论见 [removeActionListener]。

### removeActionListener

```dart
void removeActionListener(ActionListenerCallback listener)
```

从对象变化时会被通知的闭包列表中移除先前注册的闭包。

如果给定的监听器未被注册，该调用会被忽略。

如果调用了 [addActionListener]，就必须以相同的次数调用此方法，否则会造成内存泄漏。为了帮助管理并避免内存泄漏，强烈建议使用 [ActionListener] 组件在合适的时机注册和注销监听器。

{@macro flutter.widgets.Action.addActionListener}

### toKeyEventResult

```dart
KeyEventResult toKeyEventResult(
  T intent,
  covariant Object? invokeResult,
)
```

把此动作的 [invoke] 结果转换为 [KeyEventResult]。

这通常在动作是响应键盘快捷键而被调用时使用。

[invokeResult] 参数是 [invoke] 方法返回的值。

默认情况下会调用 [consumesKey]，并把返回的布尔值转换为对应结果：为 true 时转换为 [KeyEventResult.handled]，为 false 时转换为 [KeyEventResult.skipRemainingHandlers]。

具体实现可以细化 [invokeResult] 的类型，因为它们知道 [invoke] 返回的具体类型。
