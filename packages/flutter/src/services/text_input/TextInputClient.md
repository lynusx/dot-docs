---
title: TextInputClient
slug: TextInputClient-mixin
---

用于从 [TextInput] 接收信息的接口。

如果 [TextInputConfiguration.enableDeltaModel] 被设为 true，则必须实现 [DeltaTextInputClient]，而不是此类。

另请参阅：

- [TextInput.attach]
- [EditableText]，一个 [TextInputClient] 实现。
- [DeltaTextInputClient]，[TextInputClient] 的一个扩展，用于从平台文本输入接收细粒度信息。

## 实例属性

### currentAutofillScope

无设置器（setter）
此 [TextInputClient] 所属的 [AutofillScope]（如果有的话）。

如果此 [TextInputClient] 不需要自动填充支持，应返回 null。对于支持自动填充的 [TextInputClient]，返回 null 会导致它单独参与自动填充。

另请参阅：

- [AutofillGroup]，一个为其可自动填充的后代 [TextInputClient] 创建 [AutofillScope] 的组件。

### currentTextEditingValue

无设置器（setter）
此客户端持有的 [TextEditingValue] 的当前状态。

## 实例方法

### connectionClosed

```dart
void connectionClosed()
```

平台通知框架连接已关闭。

[TextInputClient] 应清理其连接并结束编辑。

### didChangeInputControl

```dart
void didChangeInputControl(
  TextInputControl? oldControl,
  TextInputControl? newControl,
)
```

框架调用此方法通知文本输入控件已发生变化。

[TextInputClient] 可以通过隐藏旧控件、显示新控件来切换到新的文本输入控件。

另请参阅：

- [TextInputControl.hide]，用于隐藏旧输入控件的方法。
- [TextInputControl.show]，用于显示新输入控件的方法。

### insertContent

```dart
void insertContent(KeyboardInsertedContent content)
```

通知客户端来自 Android 键盘的新内容插入。

### insertTextPlaceholder

```dart
void insertTextPlaceholder(Size size)
```

请求客户端添加一个文本占位符，以在文本中预留视觉空间。

例如，此方法会在响应 UIKit 请求在当前选区处添加文本占位符时被调用，比如通过 iPadOS 14 Scribble 请求额外的书写空间时。

### onFocusReceived

```dart
bool onFocusReceived()
```

通知客户端平台已将焦点移回此输入控件。

这对于支持某些浏览器（例如 iOS Safari）上的自动填充是必要的，因为这些浏览器会在自动填充之前使文本框失焦然后重新聚焦。

如果客户端获得了焦点则返回 true，否则返回 false。

### performAction

```dart
void performAction(TextInputAction action)
```

请求此客户端执行给定的操作。

### performPrivateCommand

```dart
void performPrivateCommand(String action, Map<String, dynamic> data)
```

来自输入法的请求，要求此客户端执行给定的私有命令。

这可用于提供仅为特定输入法及其客户端所知晓的特定领域功能。

另请参阅：

- [performPrivateCommand](<https://developer.android.com/reference/android/view/inputmethod/InputConnection#performPrivateCommand(java.lang.String,%20android.os.Bundle)>)，performPrivateCommand 的 Android 文档，用于从输入法发送命令。
- [sendAppPrivateCommand](https://developer.android.com/reference/android/view/inputmethod/InputMethodManager#sendAppPrivateCommand)，sendAppPrivateCommand 的 Android 文档，用于向输入法发送命令。

### performSelector

```dart
void performSelector(String selectorName)
```

执行来自 `NSStandardKeyBindingResponding` 协议的指定 macOS 专属选择器，或来自 `DefaultKeyBinding.Dict` 的用户指定选择器。

### removeTextPlaceholder

```dart
void removeTextPlaceholder()
```

请求客户端移除文本占位符。

### showAutocorrectionPromptRect

```dart
void showAutocorrectionPromptRect(int start, int end)
```

请求此客户端为给定的文本范围显示一个提示矩形，以指示待处理自动更正将改变的文本范围。

此方法仅会在 iOS 上被调用。

### showToolbar

```dart
void showToolbar()
```

请求客户端显示编辑工具栏，例如当平台通过非 Flutter 方式（如 Scribble）改变选区时。

### updateEditingValue

```dart
void updateEditingValue(TextEditingValue value)
```

请求此客户端将其编辑状态更新为给定的值。

新的 [value] 会被视为用户输入，因此可能会被应用输入格式化处理。

### updateFloatingCursor

```dart
void updateFloatingCursor(RawFloatingCursorPoint point)
```

更新浮动光标（floating cursor）的位置和状态。

另请参阅：

- [FloatingCursorDragState]，其中详细解释了浮动光标功能。
