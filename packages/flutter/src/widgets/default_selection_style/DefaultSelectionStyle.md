---
title: DefaultSelectionStyle
slug: DefaultSelectionStyle-class
---

应用于没有显式样式的后代 [EditableText] 组件的选择样式。

{@macro flutter.cupertino.CupertinoApp.defaultSelectionStyle}

{@macro flutter.material.MaterialApp.defaultSelectionStyle}

另请参阅：

- [TextSelectionTheme]：同样会为子树创建一个 [DefaultSelectionStyle]。

## 构造函数

### new

```dart
const DefaultSelectionStyle({
  Key? key,
  Color? cursorColor,
  Color? selectionColor,
  MouseCursor? mouseCursor,
  required Widget child,
})
```

创建一个默认选择样式组件，为组件树中位于它下方的所有组件指定选择相关属性。

### fallback

```dart
const DefaultSelectionStyle.fallback({Key? key})
```

一个可用 const 构造的默认选择样式，提供回退值（null）。

当给定的 [BuildContext] 没有外层的默认选择样式时，[of] 会返回该构造函数创建的实例。

该构造函数创建的 [DefaultTextStyle] 带有一个无效的 [child]，这意味着构造出的值无法被纳入组件树中。

## 静态属性

### defaultColor

默认的光标和选择颜色（半透明灰色）。

当指定的选择颜色为空时，[Text] 组件会使用这个颜色。

## 静态方法

### merge

```dart
Widget merge({
  Key? key,
  Color? cursorColor,
  Color? selectionColor,
  MouseCursor? mouseCursor,
  required Widget child,
})
```

创建一个默认选择样式，覆盖组件树中此处作用域内生效的选择样式。

任何非空参数都会替换该组件插入位置对应 [BuildContext] 上默认选择样式的相应属性。

### of

```dart
DefaultSelectionStyle of(BuildContext context)
```

包含给定 context 的最近一个该类实例。

如果不存在这样的实例，则返回由 [DefaultSelectionStyle.fallback] 创建的、包含回退值的实例。

典型用法如下：

```dart
DefaultSelectionStyle style = DefaultSelectionStyle.of(context);
```

## 实例属性

### cursorColor

文本框光标的颜色。

光标表示文本框中当前文本插入点的位置。

### mouseCursor

悬停在可选中 Text 组件上方时鼠标指针使用的 [MouseCursor]。

如果此属性为空，将使用 [SystemMouseCursors.text]。

### selectionColor

选中文本的背景颜色。
