---
title: RenderErrorBox
slug: RenderErrorBox-class
---

发生错误时用作占位符的渲染对象。

此盒将使用 [RenderErrorBox.backgroundColor] 静态属性给定的颜色进行绘制。

可以提供一条消息。为了简化这个类，从而降低此类自身成为错误来源的可能性，一旦对象创建完成，该消息就不能再更改。如果提供了消息，文本会使用 [RenderErrorBox.textStyle] 和 [RenderErrorBox.paragraphStyle] 静态属性给定的样式，绘制在背景之上。

同样出于简化此类的目的，如果父级未对约束设置边界，此盒会尝试将宽度和高度都设为 100000.0 像素，以在不使用无限值的情况下近似表示无限高。

## 构造函数

### new

```dart
RenderErrorBox([String message = ''])
```

创建一个 RenderErrorBox 渲染对象。

可以选择性地提供一条消息。如果提供了消息，会在此盒绘制时尝试渲染该消息。

## 静态属性

### backgroundColor

绘制 [RenderErrorBox] 对象背景时使用的颜色。

在调试模式下默认为红色，其他情况下默认为浅灰色。

### minimumWidth

低于此宽度时不再应用水平内边距。

如果左右内边距会使可用宽度小于此值，则文本会紧贴左边缘渲染。

### padding

围绕文本预留的距离。

这是为了确保，当 [RenderErrorBox] 放置在屏幕左上角、位于系统状态栏下方时，错误文本在状态栏下方的区域中仍然可见。

如果错误框比内边距还小，则会忽略内边距。

另请参阅：

- [minimumWidth]，控制盒需要达到多宽才会应用水平内边距。

### paragraphStyle

绘制 [RenderErrorBox] 对象时使用的段落样式。

### textStyle

绘制 [RenderErrorBox] 对象时使用的文本样式。

在调试模式下默认为黄色等宽字体，其他情况下默认为深灰色无衬线字体。

## 实例属性

### message

绘制时尝试显示的消息。
</content>
