---
title: Actions
slug: Actions-class
---

一个组件，把 [Intent] 映射到 [Action]，供其后代在调用某个 [Action] 时使用。

{@youtube 560 315 https://www.youtube.com/watch?v=XawP1i314WM}

动作通常是使用 [Shortcuts] 来调用的。也可以在包含一个环境 [Actions] 组件的 context 上使用 [Actions.invoke] 来调用。

{@tool dartpad}
本示例创建了一个自定义的 [Action] 子类 `ModifyAction` 用于修改模型，以及另一个用于保存模型的 `SaveAction`。

本示例演示了如何把参数通过 [Intent] 传递给 [Action]。动作可以从自身的构造过程中获取数据（如本例中的 `model`），也可以从调用时传入的 intent 中获取数据（如本例中的自增量 `amount`）。

本示例还演示了如何使用 Intent 来限制组件对其周围环境的依赖。本例中定义的 `SaveButton` 组件可以调用其祖先组件中定义的动作，这些动作可以根据它所在的组件树位置进行定制。它不需要知道 `SaveAction` 类，只需要知道 `SaveIntent`；它也只需要知道一个值通知器（value notifier），而不需要知道整个模型。

** See code in examples/api/lib/widgets/actions/actions.0.dart **
{@end-tool}

另请参阅：

- [Shortcuts]：一个用于把按键组合绑定到 [Intent] 的组件。
- [Intent]：一个包含运行某个 [Action] 所需配置信息的类。
- [Action]：一个用于承载和定义某个用户操作调用的类。
- [ActionDispatcher]：此组件用来管理动作的对象。

## 构造函数

### new

```dart
const Actions({
  Key? key,
  ActionDispatcher? dispatcher,
  required Map<Type, Action<Intent>> actions,
  required Widget child,
})
```

创建一个 [Actions] 组件。

## 静态方法

### find

```dart
Action<T> find(BuildContext context, {T? intent})
```

在给定的 `context` 中查找绑定到给定意图类型 `T` 的 [Action]。

会在映射了该绑定动作的 [Actions] 组件上建立依赖，这样当动作发生变化时，该 context 会被重建，并找到更新后的动作。

可选参数 `intent` 用于在无法获得所查找意图的具体类型时提供要查找的意图类型。如果未提供，则使用 `T`。

如果给定的 context 周围没有 [Actions] 组件，此函数会在调试模式下触发断言，在发布模式下抛出异常。

{@macro flutter.widgets.actions.findLimitations}

另请参阅：

- [maybeFind]：与此函数类似，但如果找不到 [Actions] 祖先，会返回 null。

### handler

```dart
VoidCallback? handler(BuildContext context, T intent)
```

返回一个 [VoidCallback] 处理器：如果动作已启用，就调用为给定 `intent` 绑定的动作；如果动作未启用，或找不到匹配的动作，则返回 null。

这适用于那些拥有类似 `onTap` 这种接受 `VoidCallback` 的处理器的组件，可以把它设置为调用此函数的结果。

会在映射了该绑定动作的 [Actions] 组件上建立依赖，这样当动作发生变化时，该 context 会被重建，并找到更新后的动作。

调用返回的回调时，[Action.invoke] 方法的返回值会被丢弃。如果需要返回值，可以考虑改用 [Actions.invoke]。

### invoke

```dart
Object? invoke(BuildContext context, T intent)
```

使用最紧密包裹给定 [BuildContext] 的 [Actions] 组件，调用与给定 [Intent] 关联的动作。

此方法返回调用该动作的 [Action.invoke] 方法所得到的结果。

如果给定的 `intent` 没有映射到任何动作，则会在层级结构中查找下一个祖先 [Actions] 组件，直到到达根节点。

如果找不到环境中的 [Actions] 组件，或者找到了合适的 [Action] 但其 [Action.isEnabled] 返回 false，此方法会抛出异常。

### maybeFind

```dart
Action<T>? maybeFind(BuildContext context, {T? intent})
```

在给定的 `context` 中查找绑定到给定意图类型 `T` 的 [Action]。

会在映射了该绑定动作的 [Actions] 组件上建立依赖，这样当动作发生变化时，该 context 会被重建，并找到更新后的动作。

可选参数 `intent` 用于在无法获得所查找意图的具体类型时提供要查找的意图类型。如果未提供，则使用 `T`。

如果给定的 context 周围没有 [Actions] 组件，此函数会返回 null。

{@template flutter.widgets.actions.findLimitations}

## 局限性：

强烈建议调用方在 `intent` 参数不为 null 时，显式将类型参数设置为 `Intent`：

```dart
Actions.find<Intent>(context, intent: intent); // 推荐做法
Actions.find(context, intent: intent); // 不推荐做法
```

如果在 `intent` 参数不为 null 时没有把类型参数设置为 `Intent`，此方法可能无法返回一个完全胜任的 `Action`。例如，除非 `T` 恰好就是 `Intent`，否则此方法无法返回一个 `Action<Intent>`——即可以绑定到任意意图的动作。这会在调试模式下触发断言。
{@endtemplate}

另请参阅：

- [find]：与此函数类似，但如果找不到 [Actions] 祖先，会抛出异常。

### maybeInvoke

```dart
Object? maybeInvoke(BuildContext context, T intent)
```

使用最紧密包裹给定 [BuildContext] 的 [Actions] 组件，调用与给定 [Intent] 关联的动作。

此方法返回调用该动作的 [Action.invoke] 方法所得到的结果。如果没有为指定的意图找到动作映射，或者找到的第一个动作已被禁用，或者该动作本身的 [Action.invoke] 返回 null，则此方法返回 null。

如果给定的 `intent` 没有映射到任何动作，则会在层级结构中查找下一个祖先 [Actions] 组件，直到到达根节点。如果找到了合适的 [Action]，但其 [Action.isEnabled] 返回 false，查找会停止，此方法返回 null。

### of

```dart
ActionDispatcher of(BuildContext context)
```

返回与最紧密包裹给定 [BuildContext] 的 [Actions] 组件关联的 [ActionDispatcher]。

如果找不到环境中的 [Actions] 组件，会返回一个新创建的 [ActionDispatcher]。

## 实例属性

### actions

{@template flutter.widgets.actions.actions}
一个从 [Intent] 键映射到 [Action<Intent>] 对象的 Map，定义了此组件所知道的动作。

出于性能考虑，建议在此处传入一个预先构建好的 Map（例如来自组件类的 final 变量），而不是在 build 函数中内联定义。
{@endtemplate}

### child

{@macro flutter.widgets.ProxyWidget.child}

### dispatcher

调用动作的 [ActionDispatcher] 对象。

这就是 [Actions.of] 返回的对象，也是 [Actions.invoke] 所使用的对象。

如果此 [dispatcher] 为 null，[Actions.of] 和 [Actions.invoke] 会沿组件树向上查找，直到找到一个设置了 dispatcher 的 Actions 组件。如果找不到这样的组件，它们就会返回/使用一个默认构造的 [ActionDispatcher]。
