---
title: AutofillGroup
slug: AutofillGroup-class
---

将多个 [AutofillClient] 组织在一起的 [AutofillScope] 组件。

共享同一个最近 [AutofillGroup] 祖先的多个 [AutofillClient] 必须一起构建，并且会被一起自动填充。

{@macro flutter.services.AutofillScope}

[AutofillGroup] 组件只了解通过 [AutofillGroupState.register] API 向其注册过的 [AutofillClient]。通常，[AutofillGroup] 不会捕获尚未挂载的 [AutofillClient]，例如某个位于 [Scrollable] 内、从未被滚动进视口的 [AutofillClient]。要解决这个问题，请确保同一个 [AutofillGroup] 内的客户端一起构建。

最上层的 [AutofillGroup] 组件（即最靠近根组件的那些）可用于在当前自动填充上下文不再相关时清理该上下文。

{@macro flutter.services.TextInput.finishAutofillContext}

默认情况下，[onDisposeAction] 被设为 [AutofillContextAction.commit]；在这种情况下，当任意一个最上层的 [AutofillGroup] 被销毁时，会通知平台保存来自当前自动填充上下文的用户输入，然后销毁当前自动填充上下文以释放资源。举例来说，你可以用一个 [AutofillGroup] 包裹某个包含 [Form]（内含大量可自动填充输入字段）的路由，这样 [Form] 的用户输入就能被平台保存下来，供未来自动填充使用。

{@tool dartpad}
一个包含多个可自动填充字段、被分组到不同 [AutofillGroup] 中的示例表单。

** See code in examples/api/lib/widgets/autofill/autofill_group.0.dart **
{@end-tool}

另请参阅：

- [AutofillContextAction]，一个枚举，包含在最上层 [AutofillGroup] 被销毁时要执行的预定义自动填充上下文清理操作。

## 构造函数

### new

```dart
const AutofillGroup({
  Key? key,
  required Widget child,
  AutofillContextAction onDisposeAction = AutofillContextAction.commit,
})
```

为可自动填充的输入字段创建一个作用域。

## 静态方法

### maybeOf

```dart
AutofillGroupState? maybeOf(BuildContext context)
```

返回包含给定 context 的最近 [AutofillGroup] 组件的 [AutofillGroupState]；如果找不到，则返回 null。

如果存在这样的 [AutofillGroup]，调用该方法会在 [context] 上创建对它的依赖关系。

{@macro flutter.widgets.AutofillGroupState}

另请参阅：

- [AutofillGroup.of]，与此方法类似，但在找不到 [AutofillGroup] 时会触发断言。
- [EditableTextState]，该方法在其中被用来获取最近的 [AutofillGroupState]。

### of

```dart
AutofillGroupState of(BuildContext context)
```

返回包含给定 context 的最近 [AutofillGroup] 组件的 [AutofillGroupState]。

如果找不到任何实例，此方法会在调试模式下触发断言，在发布模式下抛出异常。

调用该方法会在 [context] 上创建对最近 [AutofillGroup] 的依赖关系。

{@macro flutter.widgets.AutofillGroupState}

另请参阅：

- [AutofillGroup.maybeOf]，与此方法类似，但在找不到 [AutofillGroup] 时会返回 null。
- [EditableTextState]，该方法在其中被用来获取最近的 [AutofillGroupState]。

## 实例属性

### child

{@macro flutter.widgets.ProxyWidget.child}

### onDisposeAction

当该 [AutofillGroup] 是最上层的 [AutofillGroup] 并且正在被销毁时，为清理当前自动填充上下文而要执行的 [AutofillContextAction]。

{@macro flutter.services.TextInput.finishAutofillContext}

默认值为 [AutofillContextAction.commit]，即提示平台保存用户输入并销毁当前自动填充上下文。
