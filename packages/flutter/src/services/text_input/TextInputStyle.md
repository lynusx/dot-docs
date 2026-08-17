---
title: TextInputStyle
slug: TextInputStyle-class
---

当前输入客户端的文本样式信息。

另请参阅：

- [TextInputConnection.updateStyle]，使用此类向平台发送样式信息。
- [TextInputControl.updateStyle]，在自定义文本输入控件中接收此样式信息。

## 构造函数

### new

```dart
const TextInputStyle({
  String? fontFamily,
  double? fontSize,
  FontWeight? fontWeight,
  required TextDirection textDirection,
  required TextAlign textAlign,
  double? letterSpacing,
  double? wordSpacing,
  double? lineHeight,
})
```

为当前输入客户端创建文本样式信息。

## 实例属性

### fontFamily

绘制文本时使用的字体名称（例如 Roboto）。

### fontSize

绘制文本时使用的字体大小（以逻辑像素为单位）。

### fontWeight

绘制文本时使用的字重（例如粗体）。

### letterSpacing

每个字母之间添加的间距量（以逻辑像素为单位）。

### lineHeight

行高，以逻辑像素为单位。

### textAlign

文本应如何水平对齐。

### textDirection

文本的方向性。

### wordSpacing

在每个连续空白（即每个单词之间）添加的间距量（以逻辑像素为单位）。

## 实例方法

### toJson

```dart
Map<String, dynamic> toJson()
```

返回此对象表示为 JSON 对象的形式。
