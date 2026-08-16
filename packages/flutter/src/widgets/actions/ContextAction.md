---
title: ContextAction
slug: ContextAction-class
---

一个抽象的 [Action] 子类，为 [isEnabled] 和 [invoke] 方法添加了一个可选的 [BuildContext]，以便为动作提供上下文。

[ActionDispatcher.invokeAction] 会检查它要调用的动作是否是 [ContextAction]，如果是，就为其提供一个 context。

## 实例方法

### invoke

```dart
Object? invoke(T intent, [BuildContext? context])
```

重写
在动作要被执行时调用。

当动作通过 [Actions.invoke] 被调用，或直接使用 [ActionDispatcher.invokeAction] 调用时，此方法会被 [ActionDispatcher] 调用。

此方法只应由 [ActionDispatcher] 或其子类调用，且仅在 [isEnabled] 为 true 时调用。

可选参数 `context` 是调用该动作时的上下文；如果该动作是由 [ShortcutManager] 通过 [Shortcuts] 组件调用的，则会是该 [Shortcuts] 组件的 context。

重写此方法时，返回值可以是任意 Object；但把重写的返回类型改为与实际返回值匹配的类型，能提供更好的类型安全性。

例如，如果对 [invoke] 的重写返回一个 `int`，可能会这样定义：

```dart
class IncrementIntent extends Intent {
  const IncrementIntent({required this.index});

  final int index;
}

class MyIncrementAction extends ContextAction<IncrementIntent> {
  @override
  int invoke(IncrementIntent intent, [BuildContext? context]) {
    return intent.index + 1;
  }
}
```

### isEnabled

```dart
bool isEnabled(T intent, [BuildContext? context])
```

重写
如果该动作已启用并已准备好被调用，则返回 true。

[ActionDispatcher] 会在尝试调用该动作之前调用此方法。

可选参数 `context` 是调用该动作时的上下文；如果该动作是由 [ShortcutManager] 通过 [Shortcuts] 组件调用的，则会是该 [Shortcuts] 组件的 context。
