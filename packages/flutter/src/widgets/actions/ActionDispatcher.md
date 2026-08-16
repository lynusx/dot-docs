---
title: ActionDispatcher
slug: ActionDispatcher-class
---

一个动作分发器，用于调用交给它的动作。

此类上的 [invokeAction] 方法会直接调用 [Action] 对象的 [Action.invoke] 方法。

对于 [ContextAction] 类型的动作，如果没有提供 `context`，则会改用 [primaryFocus] 的 [BuildContext]。

另请参阅：

- [ShortcutManager]：使用此类来调用动作。
- [Shortcuts] 组件：定义按键到 [Intent] 的映射。
- [Actions] 组件：定义 [Intent] 类型与 [Action] 之间的映射关系。

## 构造函数

### new

```dart
const ActionDispatcher()
```

创建一个直接调用动作的动作分发器。

## 实例方法

### invokeAction

```dart
Object? invokeAction(
  covariant Action<Intent> action,
  covariant Intent intent, [
  BuildContext? context,
])
```

调用给定的 `action`，并传入给定的 `intent`。

如果提供了 `context`，该动作会使用给定的 `context` 被调用，但仅当该动作是 [ContextAction] 的子类时才如此。如果没有提供 `context`，且该动作是 [ContextAction]，则会使用来自 [primaryFocus] 的 context。

返回 [Action.invoke] 所返回的对象。

调用者在调用此函数之前，必须先从 [Action.isEnabled] 得到 `true` 的结果（如果 `action` 是 [ContextAction]，则用相同的 `context` 调用 [ContextAction.isEnabled]）。如果调用时该动作未启用，此函数会触发断言。

可以考虑使用 [invokeActionIfEnabled]，它会根据动作是否启用有条件地调用该动作，而无需事先检查。

### invokeActionIfEnabled

```dart
(bool, Object?) invokeActionIfEnabled(
  covariant Action<Intent> action,
  covariant Intent intent, [
  BuildContext? context,
])
```

调用给定的 `action`，并传入给定的 `intent`，但仅在该动作已启用时才会调用。

如果提供了 `context`，该动作会使用给定的 `context` 被调用，但仅当该动作是 [ContextAction] 的子类时才如此。如果没有提供 `context`，且该动作是 [ContextAction]，则会使用来自 [primaryFocus] 的 context。

返回值包含两部分：第一部分是一个布尔值，表示该动作是否已启用（依据 [Action.isEnabled]）；如果为 false，第二个返回值为 null；否则，第二个返回值就是 [Action.invoke] 所返回的对象。

如果动作是否启用不是需要关心的问题，可以考虑使用 [invokeAction]，这样可以避免重复调用 [Action.isEnabled]。
