---
title: TextSelectionThemeData
slug: TextSelectionThemeData-class
---

Defines the text selection visual properties for descendant [TextField] and [SelectableText] widgets.

Descendant widgets obtain the current [TextSelectionThemeData] object using [TextSelectionTheme.of]. Instances of [TextSelectionThemeData] can be customized with [TextSelectionThemeData.copyWith].

Typically a [TextSelectionThemeData] is specified as part of the overall [Theme] with [ThemeData.textSelectionTheme].

See also:

- [TextSelectionTheme], an [InheritedWidget] that propagates the theme down its subtree.
- [InputDecorationThemeData], which defines most other visual properties of text fields.

## 构造函数

### new

```dart
const TextSelectionThemeData({
  Color? cursorColor,
  Color? selectionColor,
  Color? selectionHandleColor,
})
```

Creates the set of properties used to configure [TextField]s.

## 静态方法

### lerp

```dart
TextSelectionThemeData? lerp(
  TextSelectionThemeData? a,
  TextSelectionThemeData? b,
  double t,
)
```

Linearly interpolate between two text field themes.

If both arguments are null, then null is returned.

{@macro dart.ui.shadow.lerp}

## 实例属性

### cursorColor

The color of the cursor in the text field.

The cursor indicates the current location of text insertion point in the field.

### selectionColor

The background color of selected text.

### selectionHandleColor

The color of the selection handles on the text field.

Selection handles are used to indicate the bounds of the selected text, or as a handle to drag the cursor to a new location in the text.

On iOS [TextField] and [SelectableText] cannot access [selectionHandleColor]. To set the [selectionHandleColor] on iOS, you can change the [CupertinoThemeData.selectionHandleColor] by wrapping the subtree containing your [TextField] or [SelectableText] with a [CupertinoTheme].

## 实例方法

### copyWith

```dart
TextSelectionThemeData copyWith({
  Color? cursorColor,
  Color? selectionColor,
  Color? selectionHandleColor,
})
```

Creates a copy of this object with the given fields replaced with the specified values.
