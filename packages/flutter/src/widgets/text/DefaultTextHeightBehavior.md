---
title: DefaultTextHeightBehavior
slug: DefaultTextHeightBehavior-class
---

The [TextHeightBehavior] that will apply to descendant [Text] and [EditableText] widgets which have not explicitly set [Text.textHeightBehavior].

If there is a [DefaultTextStyle] with a non-null [DefaultTextStyle.textHeightBehavior] below this widget, the [DefaultTextStyle.textHeightBehavior] will be used over this widget's [TextHeightBehavior].

See also:

- [DefaultTextStyle], which defines a [TextStyle] to apply to descendant [Text] widgets.

## 构造函数

### new

```dart
const DefaultTextHeightBehavior({
  Key? key,
  required TextHeightBehavior textHeightBehavior,
  required Widget child,
})
```

Creates a default text height behavior for the given subtree.

## 静态方法

### maybeOf

```dart
TextHeightBehavior? maybeOf(BuildContext context)
```

The closest instance of [DefaultTextHeightBehavior] that encloses the given context, or null if none is found.

If no such instance exists, this method will return `null`.

Calling this method will create a dependency on the closest [DefaultTextHeightBehavior] in the [context], if there is one.

Typical usage is as follows:

```dart
TextHeightBehavior? defaultTextHeightBehavior = DefaultTextHeightBehavior.of(context);
```

See also:

- [DefaultTextHeightBehavior.maybeOf], which is similar to this method, but asserts if no [DefaultTextHeightBehavior] ancestor is found.

### of

```dart
TextHeightBehavior of(BuildContext context)
```

The closest instance of [DefaultTextHeightBehavior] that encloses the given context.

If no such instance exists, this method will assert in debug mode, and throw an exception in release mode.

Typical usage is as follows:

```dart
TextHeightBehavior defaultTextHeightBehavior = DefaultTextHeightBehavior.of(context);
```

Calling this method will create a dependency on the closest [DefaultTextHeightBehavior] in the [context].

See also:

- [DefaultTextHeightBehavior.maybeOf], which is similar to this method, but returns null if no [DefaultTextHeightBehavior] ancestor is found.

## 实例属性

### textHeightBehavior
{@macro dart.ui.textHeightBehavior}

