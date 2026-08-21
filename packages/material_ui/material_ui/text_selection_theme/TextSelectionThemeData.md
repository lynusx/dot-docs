---
title: TextSelectionThemeData
slug: TextSelectionThemeData-class
---

定义后代 [TextField] 和 [SelectableText] 组件的文本选择视觉属性。

后代组件通过 [TextSelectionTheme.of] 获取当前的 [TextSelectionThemeData] 对象。[TextSelectionThemeData] 的实例可以通过 [TextSelectionThemeData.copyWith] 进行自定义。

通常，[TextSelectionThemeData] 会通过 [ThemeData.textSelectionTheme] 作为整体 [Theme] 的一部分指定。

另请参阅：

- [TextSelectionTheme]，一个将主题向其子树传播的 [InheritedWidget]。
- [InputDecorationThemeData]，定义了文本框的大多数其他视觉属性。

## 构造函数

### new

```dart
const TextSelectionThemeData({
  Color? cursorColor,
  Color? selectionColor,
  Color? selectionHandleColor,
})
```

创建一组用于配置 [TextField] 的属性。

## 静态方法

### lerp

```dart
TextSelectionThemeData? lerp(
  TextSelectionThemeData? a,
  TextSelectionThemeData? b,
  double t,
)
```

在两个文本框主题之间进行线性插值。

如果两个参数均为 null，则返回 null。

{@macro dart.ui.shadow.lerp}

## 实例属性

### cursorColor

文本框中光标的颜色。

光标用于指示文本框中当前文本插入点的位置。

### selectionColor

选中文本的背景颜色。

### selectionHandleColor

文本框中选择手柄的颜色。

选择手柄用于指示所选文本的边界，也可用作将光标拖动到文本中新位置的手柄。

在 iOS 上，[TextField] 和 [SelectableText] 无法访问 [selectionHandleColor]。要在 iOS 上设置 [selectionHandleColor]，可以用 [CupertinoTheme] 包裹包含 [TextField] 或 [SelectableText] 的子树，并更改其 [CupertinoThemeData.selectionHandleColor]。

## 实例方法

### copyWith

```dart
TextSelectionThemeData copyWith({
  Color? cursorColor,
  Color? selectionColor,
  Color? selectionHandleColor,
})
```

创建此对象的一个副本，并用指定的新值替换给定字段。
