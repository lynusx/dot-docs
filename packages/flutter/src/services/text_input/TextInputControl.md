---
title: TextInputControl
slug: TextInputControl-mixin
---

用于实现文本输入控件的接口，该控件接收文本编辑状态变化和可视化输入控件请求。

例如，当已连接的文本输入客户端的编辑状态发生变化，或它请求显示或隐藏输入控件时，框架会发送编辑状态变化和输入控件请求。

可以使用 [TextInput.setInputControl] 安装输入控件，并可使用 [TextInput.restorePlatformInputControl] 恢复默认的平台文本输入控件。

必须继承 [TextInputControl] 类。[TextInputControl] 的实现应调用 [TextInput.updateEditingValue]，将用户输入发送给已连接的输入客户端。

{@tool dartpad}
此示例展示了一个基本的 [TextInputControl] 实现。

** See code in examples/api/lib/services/text_input/text_input_control.0.dart **
{@end-tool}

另请参阅：

- [TextInput.setInputControl]，用于安装自定义文本输入控件的方法。
- [TextInput.restorePlatformInputControl]，用于恢复默认平台文本输入控件的方法。
- [TextInput.updateEditingValue]，用于向框架发送用户输入的方法。

## 实例方法

### attach

```dart
void attach(
  TextInputClient client,
  TextInputConfiguration configuration,
)
```

请求文本输入控件连接到给定的输入客户端。

当文本输入客户端连接时，会调用此方法。输入控件应更新自己的配置，以匹配客户端的配置。

### detach

```dart
void detach(TextInputClient client)
```

请求文本输入控件与给定的输入客户端断开连接。

当文本输入客户端断开连接时，会调用此方法。输入控件应释放为该客户端分配的所有资源。

### finishAutofillContext

```dart
void finishAutofillContext({bool shouldSave = true})
```

请求结束自动填充上下文。

另请参阅：

- [TextInput.finishAutofillContext]

### hide

```dart
void hide()
```

请求隐藏文本输入控件。

当输入控件应隐藏时，会调用此方法。

### requestAutofill

```dart
void requestAutofill()
```

向文本输入控件请求自动填充。

当自动填充界面应出现时，会调用此方法。

### setCaretRect

```dart
void setCaretRect(Rect rect)
```

通知文本输入控件插入符区域发生了变化。

当已连接输入客户端的插入符区域发生变化时，会调用此方法。

### setComposingRect

```dart
void setComposingRect(Rect rect)
```

通知文本输入控件编辑中区域发生了变化。

当已连接输入客户端的编辑中区域发生变化时，会调用此方法。

### setEditableSizeAndTransform

```dart
void setEditableSizeAndTransform(
  Size editableBoxSize,
  Matrix4 transform,
)
```

通知文本输入控件客户端位置发生了变化。

当输入控件应相对于已连接输入客户端定位自身时，会调用此方法。

### setEditingState

```dart
void setEditingState(TextEditingValue value)
```

通知文本输入控件编辑状态发生了变化。

当已连接输入客户端的编辑状态发生变化时，会调用此方法。

### setSelectionRects

```dart
void setSelectionRects(List<SelectionRect> selectionRects)
```

通知文本输入控件选区区域发生了变化。

当已连接输入客户端的选区区域发生变化时，会调用此方法。

### setStyle

```dart
void setStyle({
  required String? fontFamily,
  required double? fontSize,
  required FontWeight? fontWeight,
  required TextDirection textDirection,
  required TextAlign textAlign,
})
```

通知文本输入控件文本样式发生了变化。

当已连接输入客户端的文本样式发生变化时，会调用此方法。

### show

```dart
void show()
```

请求显示文本输入控件。

当输入控件应变为可见时，会调用此方法。

### updateConfig

```dart
void updateConfig(TextInputConfiguration configuration)
```

通知文本输入控件输入配置发生了变化。

当已连接输入客户端的配置发生变化时，会调用此方法。

### updateStyle

```dart
void updateStyle(TextInputStyle style)
```

通知文本输入控件文本样式发生了变化。

当已连接输入客户端的文本样式发生变化时，会调用此方法。

