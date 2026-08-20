---
title: TextSelectionTheme
slug: TextSelectionTheme-class
---

An inherited widget that defines the appearance of text selection in this widget's subtree.

Values specified here are used for [TextField] and [SelectableText] properties that are not given an explicit non-null value.

<callout-box>

Here is an example of a text selection theme that applies a blue cursor color with light blue selection handles to the child text field.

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

This widget also creates a [DefaultSelectionStyle] for its subtree with [data].

## 构造函数

### new

```dart
const TextSelectionTheme({
  super.key,
  required TextSelectionThemeData data,
  required Widget _child,
})
```

Creates a text selection theme widget that specifies the text selection properties for all widgets below it in the widget tree.

## 静态方法

### of

```dart
TextSelectionThemeData of(BuildContext context)
```

Returns the [data] from the closest [TextSelectionTheme] ancestor. If there is no ancestor, it returns [ThemeData.textSelectionTheme]. Applications can assume that the returned value will not be null.

Typical usage is as follows:

```dart
TextSelectionThemeData theme = TextSelectionTheme.of(context);
```

## 实例属性

### data

The properties for descendant [TextField] and [SelectableText] widgets.
