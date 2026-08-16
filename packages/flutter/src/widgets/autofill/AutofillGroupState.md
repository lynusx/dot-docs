---
title: AutofillGroupState
slug: AutofillGroupState-class
---

与某个 [AutofillGroup] 组件关联的 state。

{@template flutter.widgets.AutofillGroupState}
[AutofillGroupState] 可用于在某个 [AutofillClient] 进入该 [AutofillGroup] 时（例如，某个 [EditableText] 被挂载或重新挂载到该 [AutofillGroup] 的子树上时）注册该 [AutofillClient]，并在它退出时（例如，某个 [EditableText] 被卸载或从该 [AutofillGroup] 的子树中移出时）取消注册。

[AutofillGroupState] 类还提供了 [AutofillGroupState.attach] 方法，支持自动填充的 [TextInputClient] 可以调用它（而非 [TextInput.attach]）来创建一个 [TextInputConnection]，与平台的文本输入系统交互。
{@endtemplate}

通常通过 [AutofillGroup.of] 获取。

## 实例方法

### register

```dart
void register(AutofillClient client)
```

将该 [AutofillClient] 添加到该 [AutofillGroup] 中。

通常，当某个输入字段需要注册到新的 [AutofillGroup] 时，支持自动填充的 [TextInputClient]（例如 [EditableTextState]）会在 [State.didChangeDependencies] 中调用此方法。

另请参阅：

- [EditableTextState.didChangeDependencies]，该方法在其中被调用，以便在需要时更新当前的 [AutofillScope]。

### unregister

```dart
void unregister(String autofillId)
```

从该 [AutofillGroup] 中移除具有给定 `autofillId` 的 [AutofillClient]。

通常，应在某个文本字段被销毁时，或在它注册到另一个 [AutofillGroup] 之前，调用此方法。

另请参阅：

- [EditableTextState.didChangeDependencies]，该方法在其中被调用，以便从此前的 [AutofillScope] 中取消注册。
- [EditableTextState.dispose]，该方法在其中被调用，以便在该组件即将从树中移除时从当前 [AutofillScope] 中取消注册。
