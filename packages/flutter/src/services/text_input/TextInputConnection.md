---
title: TextInputConnection
slug: TextInputConnection-class
---

用于与文本输入控件交互的接口。

另请参阅：

- [TextInput.attach]，用于在系统文本输入与 [TextInputClient] 之间建立 [TextInputConnection] 的方法。
- [EditableText]，一个使用 [TextInputConnection] 连接并与系统文本输入交互的 [TextInputClient]。

## 静态方法

### debugResetId

```dart
void debugResetId({int to = 1})
```

出于测试目的，重置内部 ID 计数器。

如果断言被禁用，此调用无效。从应用代码中调用它很可能会破坏应用的文本输入功能。

## 实例属性

### attached

无设置器（setter）
此连接当前是否正在与文本输入控件交互。

### scribbleInProgress

无设置器（setter）
当前是否有正在进行的 Scribble 交互。

这用于确保在 UIKit 于 Scribble 交互期间改变选区时，选区手柄（selection handle）仍会显示。

## 实例方法

### close

```dart
void close()
```

停止与文本输入控件交互。

调用此方法后，如果在此动画帧内没有其他客户端连接到该文本输入控件，它可能会消失。

### connectionClosedReceived

```dart
void connectionClosedReceived()
```

平台发送了通知，告知连接已关闭。

[TextInputConnection] 应清理当前的客户端连接。

### requestAutofill

```dart
void requestAutofill()
```

请求系统自动填充界面出现。

目前仅在 Android 上有效。其他平台不会响应此消息。

另请参阅：

- [EditableText]，一个在获得焦点时调用此方法的 [TextInputClient]。

### setCaretRect

```dart
void setCaretRect(Rect rect)
```

发送插入符矩形的坐标。在 macOS 上，此信息用于定位重音符号选择菜单。

### setComposingRect

```dart
void setComposingRect(Rect rect)
```

发送覆盖客户端中当前正在编辑（composing）文本的最小矩形。

如果给定 [Rect] 的 4 个坐标中有任意一个不是有限值，将改为发送一个尺寸为 (-1, -1) 的 [Rect]。

此信息用于在各平台上定位输入法候选词菜单。

### setEditableSizeAndTransform

```dart
void setEditableSizeAndTransform(
  Size editableBoxSize,
  Matrix4 transform,
)
```

将可编辑文本的尺寸和变换发送给引擎。

这些值以平台消息的形式发送，例如可用于在 web 上正确定位和调整 HTML 输入字段的尺寸。

1. [editableBoxSize]：渲染的可编辑框的尺寸。

2. [transform]：一个将本地绘制坐标系映射到 [PipelineOwner.rootNode] 的矩阵。

### setEditingState

```dart
void setEditingState(TextEditingValue value)
```

请求文本输入控件将其内部状态更改为与给定状态匹配。

### setSelectionRects

```dart
void setSelectionRects(List<SelectionRect> selectionRects)
```

将客户端中当前选中字形的边界框发送给平台的文本输入插件。

引擎会在 UIDirectScribbleInteraction 期间使用这些信息。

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

发送文本样式信息。

Flutter Web 引擎使用此信息来更改隐藏原生输入框内容的样式，从而使内容尺寸与可编辑组件的内容尺寸相匹配。

### show

```dart
void show()
```

请求文本输入控件变为可见。

### updateConfig

```dart
void updateConfig(TextInputConfiguration configuration)
```

请求文本输入控件根据新的 [TextInputConfiguration] 更新自身。

### updateStyle

```dart
void updateStyle(TextInputStyle style)
```

发送文本样式信息。

Flutter Web 引擎使用此信息来更改隐藏原生输入框内容的样式，从而使内容尺寸与可编辑组件的内容尺寸相匹配。
