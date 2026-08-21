---
title: TextSelectionTheme
slug: TextSelectionTheme-class
---

一个继承型组件，用于定义此组件子树中文本选择的外观。

此处指定的值将用于未显式赋予非空值的 [TextField] 和 [SelectableText] 属性。

<callout-box>

以下是一个文本选择主题的示例，它为子文本框应用了蓝色光标颜色和浅蓝色的选择手柄。

```dart
const TextSelectionTheme(
  data: TextSelectionThemeData(
    cursorColor: Colors.blue,
    selectionHandleColor: Colors.lightBlue,
  ),
  child: TextField(),
)
```

</callout-box>

此组件还会以 [data] 为其子树创建一个 [DefaultSelectionStyle]。

## 构造函数

### new

```dart
const TextSelectionTheme({
  super.key,
  required TextSelectionThemeData data,
  required Widget _child,
})
```

创建一个文本选择主题组件，为组件树中位于其下方的所有组件指定文本选择属性。

## 静态方法

### of

```dart
TextSelectionThemeData of(BuildContext context)
```

返回最近的 [TextSelectionTheme] 祖先节点的 [data]。如果没有祖先节点，则返回 [ThemeData.textSelectionTheme]。应用程序可以假定返回值不会为 null。

典型用法如下：

```dart
TextSelectionThemeData theme = TextSelectionTheme.of(context);
```

## 实例属性

### data

后代 [TextField] 和 [SelectableText] 组件所使用的属性。
