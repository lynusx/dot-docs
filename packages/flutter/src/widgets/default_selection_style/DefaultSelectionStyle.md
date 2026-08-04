---
title: DefaultSelectionStyle
slug: DefaultSelectionStyle-class
---

The selection style to apply to descendant [EditableText] widgets which don't have an explicit style.

{@macro flutter.cupertino.CupertinoApp.defaultSelectionStyle}

{@macro flutter.material.MaterialApp.defaultSelectionStyle}

See also:
- [TextSelectionTheme]: which also creates a [DefaultSelectionStyle] for the subtree.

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

Creates a default selection style widget that specifies the selection properties for all widgets below it in the widget tree.

### fallback

```dart
const DefaultSelectionStyle.fallback({Key? key})
```

A const-constructable default selection style that provides fallback values (null).

Returned from [of] when the given [BuildContext] doesn't have an enclosing default selection style.

This constructor creates a [DefaultTextStyle] with an invalid [child], which means the constructed value cannot be incorporated into the tree.

## 静态属性

### defaultColor
The default cursor and selection color (semi-transparent grey).

This is the color that the [Text] widget uses when the specified selection color is null.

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

Creates a default selection style that overrides the selection styles in scope at this point in the widget tree.

Any Arguments that are not null replace the corresponding properties on the default selection style for the [BuildContext] where the widget is inserted.

### of

```dart
DefaultSelectionStyle of(BuildContext context)
```

The closest instance of this class that encloses the given context.

If no such instance exists, returns an instance created by [DefaultSelectionStyle.fallback], which contains fallback values.

Typical usage is as follows:

```dart
DefaultSelectionStyle style = DefaultSelectionStyle.of(context);
```

## 实例属性

### cursorColor
The color of the text field's cursor.

The cursor indicates the current location of the text insertion point in the field.

### mouseCursor
The [MouseCursor] for mouse pointers hovering over selectable Text widgets.

If this property is null, [SystemMouseCursors.text] will be used.

### selectionColor
The background color of selected text.

