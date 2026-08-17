---
title: TextInput
slug: TextInput-class
---

面向系统文本输入控件的一个底层接口。

要开始与系统的文本输入控件交互，需调用 [attach]，以在系统文本输入控件与 [TextInputClient] 之间建立一个 [TextInputConnection]。用于与文本输入控件交互的大多数命令都位于返回的 [TextInputConnection] 中。系统文本输入与 [TextInputClient] 之间的通信是异步的。

平台文本输入插件（代表系统的文本输入）与 [TextInputClient] 通常各自独立维护自己的文本编辑状态（[TextEditingValue]）。只要 [TextInputClient] 保持连接，就必须让两者保持同步。当任意一方的文本编辑状态发生变化时，可以使用以下方法发送 [TextEditingValue] 来更新另一方：

- [TextInput.attach] 方法允许 [TextInputClient] 建立与文本输入的连接。其 `configuration` 参数中的一个可选字段可用于指定平台文本输入插件 [TextEditingValue] 的初始值。

- [TextInputClient] 使用 [TextInputConnection.setEditingState] 将自己的 [TextEditingValue] 发送给平台文本输入插件。

- 平台文本输入插件通过 "TextInput.setEditingState" 消息，将自己的 [TextEditingValue] 发送给已连接的 [TextInputClient]。

- 当自动填充发生在一个已断开连接的 [TextInputClient] 上时，平台文本输入插件会将 [TextEditingValue] 发送给已连接的 [TextInputClient] 所属的 [AutofillScope]，再由 [AutofillScope] 将该值转发给正确的 [TextInputClient]。

在同步 [TextEditingValue] 时，如果双方都试图发送各自的更新，通信可能会陷入死循环。为缓解这一问题，规定只有 [TextInputClient] 可以修改收到的 [TextEditingValue]，而平台文本输入插件必须原样接受收到的 [TextEditingValue]。具体来说：

- 当 [TextInputClient] 从平台文本输入插件收到新的 [TextEditingValue] 时，可以修改该值（例如应用 [TextInputFormatter]）。如果决定这样做，就必须将更新后的 [TextEditingValue] 发回平台文本输入插件，以保持 [TextEditingValue] 的同步。

- 当平台文本输入插件从已连接的 [TextInputClient] 收到新值时，必须原样接受该新值，以避免再发回一个更新后的值。

另请参阅：

- [TextField]，一个允许用户输入文本的组件。
- [EditableText]，一个 [TextInputClient]，在需要从键盘获取用户输入时会连接到 [TextInput]。

## 静态属性

### scribbleClients

无设置器（setter）
用于在 Flutter SDK 内部测试，以获取当前已注册的 [ScribbleClient] 列表。

## 静态方法

### attach

```dart
TextInputConnection attach(
  TextInputClient client,
  TextInputConfiguration configuration,
)
```

开始与文本输入控件交互。

调用此函数有助于多个客户端协调，判断当前是哪一个正在与文本输入控件交互。返回的 [TextInputConnection] 提供了实际与文本输入控件交互的接口。

不再希望与文本输入控件交互的客户端，应对返回的 [TextInputConnection] 调用 [TextInputConnection.close]。

### ensureInitialized

```dart
void ensureInitialized()
```

确保已设置好 [TextInput] 实例，使平台可以在文本输入方法通道上处理消息。

### finishAutofillContext

```dart
void finishAutofillContext({bool shouldSave = true})
```

结束当前的自动填充上下文；如果 `shouldSave` 为 true，还会保存用户输入以供将来使用。

通常应在用户完成输入后调用此方法。例如，在 [Form] 中，一般会在其内容提交前后立即调用。

最顶层的 [AutofillGroup] 在被释放（dispose）时，也会自动调用 [finishAutofillContext]。可以在 [AutofillGroup.onDisposeAction] 中覆盖默认行为。

{@template flutter.services.TextInput.finishAutofillContext}
自动填充上下文是存在于平台文本输入插件中的一组输入字段的集合。当以 `shouldSave` 设为 true 的方式调用 [TextInput.finishAutofillContext] 时，鼓励平台在该上下文被销毁之前，保存当前自动填充上下文中存储的用户输入。

目前，任何时刻至多只能存在一个自动填充上下文。当 [AutofillGroup] 中的任意输入字段请求自动填充时（当支持自动填充的 [EditableText] 获得焦点时会自动发生），当前的自动填充上下文会将该 [AutofillGroup] 的内容合并进自身。如果不存在现有的自动填充上下文，则会创建一个新的上下文，用于容纳该组中新增的输入字段。

输入字段一旦被加入某个自动填充上下文，就会一直留在该上下文中，直到该上下文被销毁。为防止泄漏，应调用 [TextInput.finishAutofillContext]，以向文本输入插件发出信号，表明用户已完成当前自动填充上下文中的输入。平台文本输入插件会根据 `shouldSave` 参数的值，鼓励或不鼓励平台保存用户输入。平台通常会显示一个“是否保存以供自动填充？”的提示，供用户确认。
{@endtemplate}

在许多平台上，调用 [finishAutofillContext] 会显示保存用户输入的对话框，并打断用户的操作流程。理想情况下，每个屏幕最多只应显示一次该对话框。可以考虑移除过早调用的 [finishAutofillContext]，以避免过于频繁地显示保存用户输入的界面。不过，在不存在现有自动填充上下文的情况下调用 [finishAutofillContext]，通常不会弹出保存用户输入的界面。

另请参阅：

- [EditableText.autofillHints]，其中有关于自动填充保存问题排查的提示。
- [AutofillGroup.onDisposeAction]，一个可配置的操作，会在最顶层的 [AutofillGroup] 被释放时运行。

### registerScribbleElement

```dart
void registerScribbleElement(
  String elementIdentifier,
  ScribbleClient scribbleClient,
)
```

使用 [elementIdentifier] 注册一个可被引擎聚焦的 [ScribbleClient]。

例如，已注册的 [ScribbleClient] 列表用于响应 iPad 上的 UIIndirectScribbleInteraction。

### restorePlatformInputControl

```dart
void restorePlatformInputControl()
```

恢复默认的平台文本输入控件。

另请参阅：

- [TextInput.setInputControl]，用于设置自定义输入控件，或移除可视化输入控件的方法。

### setChannel

```dart
void setChannel(MethodChannel newChannel)
```

设置用于与系统文本输入控件通信的 [MethodChannel]。

此方法仅用于 Flutter SDK 内部测试。更改此设置会破坏文本输入功能。如果断言被禁用，此方法无效。

### setInputControl

```dart
void setInputControl(TextInputControl? newControl)
```

设置当前的文本输入控件。

当前的文本输入控件会接收来自框架的文本输入状态变化，以及可视化文本输入控件请求（例如显示和隐藏输入控件）。

将当前文本输入控件设为 `null` 会移除可视化文本输入控件。

另请参阅：

- [TextInputControl]，用于实现文本输入控件的接口。
- [TextInput.restorePlatformInputControl]，用于恢复默认平台文本输入控件的方法。

### unregisterScribbleElement

```dart
void unregisterScribbleElement(String elementIdentifier)
```

注销使用 [elementIdentifier] 的 [ScribbleClient]。

### updateEditingValue

```dart
void updateEditingValue(TextEditingValue value)
```

更新已连接的输入客户端的编辑值。

文本输入控件的实现应调用此方法，向已连接的输入客户端发送编辑值更新。

## 实例属性

### scribbleInProgress

无设置器（setter）
如果当前正在进行手写（scribble）交互，则返回 true。
